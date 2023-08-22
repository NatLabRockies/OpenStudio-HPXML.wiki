Here are the general steps:
1. [TODO: Update HPXML Schema if needed]
2. Update the [EPValidator.xml schematron document](https://github.com/NREL/OpenStudio-HPXML/blob/master/HPXMLtoOpenStudio/resources/hpxml_schematron/EPvalidator.xml) to describe what new HPXML required/optional inputs are accepted.
3. Update the [HPXML ruby class](https://github.com/NREL/OpenStudio-HPXML/blob/master/HPXMLtoOpenStudio/resources/hpxml.rb) to allow reading the new inputs from and writing the new inputs to an HPXML file.
4. Create (or update) a test/sample HPXML file that exercises the new feature. Update the ... [TODO]
5. Update the [workflow inputs documentation](https://github.com/NREL/OpenStudio-HPXML/blob/master/docs/source/workflow_inputs.rst) to describe the new inputs and its data type, constraints, etc.
6. [TODO]