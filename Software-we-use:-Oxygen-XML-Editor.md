# Oxygen XML Editor

[Oxygen XML Editor](https://www.oxygenxml.com) is a tool for XML authoring and development. Tailored for beginners to experts, it's versatile, compatible across platforms, and available as a standalone app or Eclipse plug-in. Boasting robust support for XML technologies, it offers tools for easy creation, editing, and publishing.
### Useful Plugins

- Java Classes Generator
- JSON Schema Documentation Generator
- OpenAPI Tester
- Oxygen Emmet Plugin
- Oxygen Emmet Plugin
- XSD to JSON Schema converter
- XSpec Framework
- XSpec Helper Viewer

###### Note: Plugins in Oxygen can be installed [automatically](https://www.oxygenxml.com/doc/versions/25.1/ug-editor/topics/howto-install-plugins.html#howto-install-plugins__automatic) or [manually](https://www.oxygenxml.com/doc/versions/25.1/ug-editor/topics/howto-install-plugins.html#howto-install-plugins__manual)

### Scenario Transformation Setup

This is an opinionated view, but Oxygen has a variety of configuration options for setting up [a scenario for applying one or more XSLT transformations against a source document](https://www.oxygenxml.com/doc/versions/24.1/ug-editor/topics/xslt-transformation.html), [a scenario for executing a XProc pipeline](https://www.oxygenxml.com/doc/versions/24.1/ug-editor/topics/xproc-transformation-scenario.html), and [many more](https://www.oxygenxml.com/doc/versions/24.1/ug-editor/topics/defining-new-transformation-scenario.html).

Below is how some of us use [Editor Variables](https://www.oxygenxml.com/doc/versions/24.1/ug-editor/topics/editor-variables.html) and other configuration elements. As a rule, some of us will use a variable for the source document and hard-code the path to the transform or XProc pipeline when running the scenarios interactively.

1. Open the XSLT stylesheet you will use for the transform, for example [`nist-metaschema-COMPOSE.xsl`](https://github.com/usnistgov/metaschema/blob/86952d7b283c41dcfcfcd68ceb7b7e1e2e289c9b/toolchains/xslt-M4/nist-metaschema-COMPOSE.xsl).
1. Open an input file for transforms in a XSLT stylesheet, like the [`oscal_ssp_metaschema.xml`](https://github.com/usnistgov/OSCAL/blob/51d5de22c181477e3f9cf08789c4399fff013f14/src/metaschema/oscal_ssp_metaschema.xml) Metaschema module.
1. Open the scenario menu or click the Ctrl+Shift+C keyboard shortcut.
1. In the scenario menu, provide an appropriate name like `nist-metaschema-COMPOSE`.
1. For the XML URL for the input file, use the variable `${currentFileURL}`.
1. For the XSL URL for the stylesheet, do not use a variable, but hard-code the path toe transform on the workstation like `/path/to/code/repos/oscal/branches/origin/develop/build/metaschema/toolchains/xslt-M4/nist-metaschema-COMPOSE.xsl`

![image](https://user-images.githubusercontent.com/94922603/233764250-17bb6d47-d3d0-4312-8057-9dccb65fed5b.png)

This configuration will allow you to switch different inputs for testing while using the same stylesheet.


