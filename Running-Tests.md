# XSLT Implementation Tests

## Manual Schema Testing

By convention, developers in the Metaschema project for schema-based (JSON Schema and XML Schema) provide a test schema and two or more example document instances. For the two or more example document instances that end in `_PASS.json` or `_PASS.xml` indicate the examples should correctly validate against the schema and produce no errors. Example document instances that end in `_FAIL.json` or `_FAIL.xml` should not correctly validate against the schema, with a validator yielding one or more relevant errors because the document is missing required data elements or the existing data elements are not correct.

A developer can use [`xmllint`](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html) or [`ajv`](https://github.com/ajv-validator/ajv-cli) to validate an example JSON or XML document instance respectively against its schema.

Developers can also use the OxygenXML IDE to validate a document instance with JSON Schema and XML Schema by the following the instructions below.

1. Open the example document instance in the IDE.

![image](https://github.com/usnistgov/metaschema/assets/94922603/6eabaefa-8744-4cfc-bbab-6c9aae47ff03)

2. Open the validate wizard menu and select validate with.

![image](https://github.com/usnistgov/metaschema/assets/94922603/7348554c-5e21-4700-a09c-b14b0ba2f326)

3. Select the appropriate schema (in this case JSON) and use the file picker to find the schema.

![image](https://github.com/usnistgov/metaschema/assets/94922603/1c6abe16-ae9c-4f16-a868-975dd38a3a6c)

4. Review the output and determine if the document yields one or more errors or no errors as appropriate for the given test.

![image](https://github.com/usnistgov/metaschema/assets/94922603/3fac9514-af34-4ef4-b136-3a714aa082df)



## XSpec Tests