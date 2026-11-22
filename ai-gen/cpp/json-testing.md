# JSON testing in C++
In C++, there is no mainstream, out-of-the-box library that automatically turns a JSON Schema file into a RapidCheck generator. Instead, the standard approach is to build a recursive generator in RapidCheck that parses a JSON Schema object (using a library like `nlohmann/json`) and dispatches to RapidCheck combinators (`rc::gen::*`).

Because RapidCheck's combinators preserve shrinking automatically, writing a recursive schema interpreter gives you both schema-compliant test data and minimal failing examples.

## 0. my note
link to json schema reference, example for `enum`:
* https://json-schema.org/learn/miscellaneous-examples#enumerated-values

## 1. Recursive Schema-to-Generator Pattern (nlohmann/json + RapidCheck)

Below is a practical starting point that interprets core JSON Schema keywords (type, properties, required, items, enum, minimum/maximum) and returns an `rc::Gen<nlohmann::json>`:

```cpp
#include <rapidcheck.h>
#include <nlohmann/json.hpp>
#include <vector>
#include <string>

using json = nlohmann::json;

rc::Gen<json> genFromSchema(const json& schema) {
    // 1. Handle "enum"
    if (schema.contains("enum") && schema["enum"].is_array()) {
        std::vector<json> choices = schema["enum"].get<std::vector<json>>();
        return rc::gen::elementOf(choices);
    }

    // 2. Handle "oneOf" / "anyOf"
    if (schema.contains("oneOf") || schema.contains("anyOf")) {
        const auto& subschemas = schema.contains("oneOf") ? schema["oneOf"] : schema["anyOf"];
        std::vector<rc::Gen<json>> gens;
        for (const auto& sub : subschemas) {
            gens.push_back(genFromSchema(sub));
        }
        return rc::gen::oneOf(gens);
    }

    std::string type = schema.value("type", "object");

    // 3. Primitives
    if (type == "null") {
        return rc::gen::just(json(nullptr));
    }
    if (type == "boolean") {
        return rc::gen::map(rc::gen::arbitrary<bool>(), [](bool b) { return json(b); });
    }
    if (type == "integer") {
        int min = schema.value("minimum", -1000);
        int max = schema.value("maximum", 1000);
        return rc::gen::map(rc::gen::inRange(min, max + 1), [](int v) { return json(v); });
    }
    if (type == "number") {
        double min = schema.value("minimum", -1000.0);
        double max = schema.value("maximum", 1000.0);
        return rc::gen::map(rc::gen::arbitrary<double>(), [min, max](double d) {
            // Clamp or scale into range as needed
            return json(std::clamp(d, min, max));
        });
    }
    if (type == "string") {
        // Note: For regex "pattern", consider a library like PCRE/RE2 or custom string gen
        return rc::gen::map(rc::gen::arbitrary<std::string>(), [](const std::string& s) {
            return json(s);
        });
    }

    // 4. Arrays
    if (type == "array") {
        rc::Gen<json> itemGen = schema.contains("items") 
            ? genFromSchema(schema["items"]) 
            : rc::gen::just(json(nullptr));
            
        return rc::gen::map(
            rc::gen::container<std::vector<json>>(itemGen),
            [](const std::vector<json>& vec) { return json(vec); }
        );
    }

    // 5. Objects
    if (type == "object") {
        return rc::gen::exec([schema]() -> json {
            json obj = json::object();
            if (!schema.contains("properties")) return obj;

            std::set<std::string> required;
            if (schema.contains("required")) {
                for (const auto& req : schema["required"]) {
                    required.insert(req.get<std::string>());
                }
            }

            for (const auto& [key, propSchema] : schema["properties"].items()) {
                bool isReq = required.count(key) > 0;
                // Generate required fields always; optional fields 50% of the time
                if (isReq || *rc::gen::arbitrary<bool>()) {
                    obj[key] = *genFromSchema(propSchema);
                }
            }
            return obj;
        });
    }

    return rc::gen::just(json(nullptr));
}
```
Använd koden med försiktighet.

Usage in a Property Test

```cpp
TEST(SchemaTest, ParserAcceptsValidSchemaInputs) {
    json schema = R"({
        "type": "object",
        "required": ["id", "tags"],
        "properties": {
            "id": { "type": "integer", "minimum": 1, "maximum": 100 },
            "name": { "type": "string" },
            "tags": { "type": "array", "items": { "type": "string" } }
        }
    })"_json;

    rc::check("validates against schema", [&]() {
        json payload = *genFromSchema(schema);
        RC_ASSERT(mySystemUnderTest(payload.dump()));
    });
}
```
Använd koden med försiktighet.

## 2. Key Caveats & Practical Tips

* Shrinking with `rc::gen::exec`: Notice the object builder above uses `rc::gen::exec` (monadic generation). While `rc::gen::exec` shrinks well in RapidCheck, if your objects have a fixed set of keys, combining generators via `rc::gen::apply` or `rc::gen::tuple` shrinks slightly more deterministically.
* Handling `$ref` and Recursion: If your schema uses `$ref` (e.g., `#/$defs/Node`) or recursive trees, pass the root schema document down through `genFromSchema` to resolve JSON Pointers (`schema.at(nlohmann::json::json_pointer(ref))`) and pass a depth counter to prevent infinite recursion.
* Typed C++ Structs Alternative: If your schema is derived from C++ structs rather than an external .json file, you don't need a runtime schema interpreter. Define an `rc::Arbitrary<MyStruct>` specialization in RapidCheck and serialize the struct directly to JSON using `nlohmann/json`, Glaze, or reflect-cpp. [1](/goto?url=CAESXgHEIkXXGbirQxILz0MfF5qqZC554akGBI0ZO7znOGvFn29DDO-KfZsKu6Mptx2CFSSgDxA6Swi-5b-gKJmqEyXqAVqmI0BlYJuwDlBKAcOUElMbMYUx8YArx9Yecy8), [2](/goto?url=CAESiwEBxCJF19WnC84UpxiZOyXdUS2fgDl-Up_bZJ_EK8zDRT6pBSm3yn4Db310-sSnejTJvpozJUci0ufKpD3YA2jzIGei3NPqmli57G4xG2Ju47Utz1y_13o7dHjm0rdmLJL3f_gIO9z1mmeLWO1s3z7M4K5Or8YnleoB9PFQ9b8i57On700ZkoH_udca)
* Negative Testing (Invalid Inputs): To test how your parser handles malformed inputs, write a mutator generator (`rc::gen::map`) that takes a valid json from genFromSchema and randomly deletes a "required" key, flips a field's type, or injects out-of-range numbers.

If you share a bit more about your setup, I can tailor this further:
* JSON library you are using (e.g., nlohmann/json, RapidJSON, Glaze)
* Advanced schema keywords you need (such as $ref, allOf, pattern regexes, or format constraints)
* Whether you need valid inputs only or mutated invalid inputs for negative testing
