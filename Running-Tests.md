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

A developer can use the [the XSpec CLI for Linux, macOS, and Windows environments](https://github.com/xspec/xspec/wiki/Running-Scenarios#shellbatch-scripts) to run the tests or opt to run them using the scenario runner integrated into the OxygenXML IDE. To do the latter, review the following steps.

1. Open the relevant XSpec file in the IDE.
 
![image](https://github.com/usnistgov/metaschema/assets/94922603/d5d0837b-cb39-4b57-aeb0-8f48b5b22448)

2. Select the default XSpec runner (in step 3) to open the HTML-based report in your default browser or use the integrated [XSpec Helper Plugin](https://www.oxygenxml.com/doc/versions/25.1/ug-editor/topics/xspec-helper-view-addon.html) to view the results integrated into the IDE.

3. For the default XSpec runner, click the Configuration Transformation Scenarios wizard and select the XSpec file, then click the Apply Associated button.

![image](https://github.com/usnistgov/metaschema/assets/94922603/18d480c7-36ed-4620-b141-21d0584a6966)

![image](https://github.com/usnistgov/metaschema/assets/94922603/d4ca8bf0-62d5-4a56-a6d9-4f30d6b46cca)

4. Select the Window > Show View > XSpec Helper options in the ribbon menu. Then click the green play button specifically in the plugin to review results.

![image](https://github.com/usnistgov/metaschema/assets/94922603/fd2676ac-eead-42f9-ae80-24ebf808a5be)

![image](https://github.com/usnistgov/metaschema/assets/94922603/9df3941b-e00e-4bb0-8e19-984e4750c61a)
