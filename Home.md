The Black Duck I/O format is a JSON-LD based format used to model data for exchange between Black Duck products. At a high level, the format represents a graph as a list of related nodes. The nodes in the graph represent things like projects, components (and their versions), licenses, files, etc. While the format is syntactically nothing more then JSON-LD, a Java based API exists to simplify the semantic creation of Black Duck I/O data.

## Getting Started

While technically Black Duck I/O data can be produced by any tool that generates JSON, we have defined a Java API to help generate things in a predicable way.

The artifact coordinate is currently `com.blackducksoftware.bdio:bdio:2.0.0-SNAPSHOT`

To generate a Black Duck I/O document, you need to have an output stream to write to and a "linked data context":

````
try (BillOfMaterialsWriter writer = new BillOfMaterialsWriter(new LinkedDataContext(), out)) {
    // Call `writer.write(Node)` a lot...
}
````

The `Node` type has a number of implementations that allow you to produce nodes in the Black Duck I/O graph. Each node has a unique identifier which you must set, although the type is `String` you should always use a fully qualified URI as the identifier. The easiest to use `Node` instances are the "model" types, in particular the sub-classes of `AbstractTopLevelModel`.

You can split a single node over multiple calls to write however, you should not include the same properties twice (unless it is a list property). This is because properties will be merged based on their node identifier and parsing will fail if, for example, you have the property specified twice (i.e. you produce a list of values when we were expecting a single value).

While the Black Duck I/O writer will not enforce what nodes you write out, keep in kind the following guidelines:

* The `BillOfMaterials` node with the specification version SHOULD be the first node written
* There SHOULD only be exactly one `BillOfMaterials` node identifier
* There SHOULD only be exactly one `Project` node identifier

If you find the statement "only one X node identifier" is a little vague, remember you can write nodes in parts; technically you can call `writer.write(...)` multiple times with a `Project` node, but only if the nodes have the same identifier. Also note that if you are consuming Black Duck I/O data, you MUST handle the case where there are zero or more `BillOfMaterials` nodes and/or `Project` nodes.

## Java API Examples

### Simple Protex Project

The first example is similar to what the Hub's Protex BOM tool does (in fact the only thing missing is the report processing).

````
final LinkedDataContext context = new LinkedDataContext();
try (BillOfMaterialsWriter writer = new BillOfMaterialsWriter(context, out)) {
    BillOfMaterials bom = new BillOfMaterials();
    bom.setId("http://protex.example.com/p/projects/c_foobar_5000#SPDXRef-DOCUMENT");
    bom.setName("FooBar");
    bom.setSpecVersion(context.getSpecVersion());
    bom.setCreationInfo(CreationInfo.currentTool());
    writer.write(bom);
 
    Project project = new Project();
    project.setId("http://protex.example.com/p/projects/c_foobar_5000");
    project.setName("Hub Project Name");
    project.setVersion("1.0");
    writer.write(project);
 
    for (SourceFileInfoNode sourceFile : codeTreeApi.getFileInfo("c_foobar_5000", "/", -1, false, CharEncoding.NONE)) {
        File file = new File();
        file.setId("http://protex.example.com/p/projects/c_foobar_5000/files/" + sourceFile.getName());
        if (sourceFile.getExactSha1Checksum() != null) {
            file.addChecksum(Checksum.sha1(HashCode.fromString(sourceFile.getExactSha1Checksum())));
        }
        writer.write(file);
    }
}
````

This example shows us including both a BOM node and a project node, as well as a bunch of file nodes. We are only including a single node per identifier. We do leverage the "embedded type" of `Checksum` which is a `Node` instance that can be embedded in another node (in this case the checksum node is embedded in the file node). The `Checksum` class has a `sha1` helper for creating `Checksum` nodes that represent a SHA-1 hash.

### Dependency Tree

The next example shows how you can relate nodes via a relationship. In this case we will say that a component dynamically links (or is dependent on) another component.

````
final LinkedDataContext context = new LinkedDataContext();
try (BillOfMaterialsWriter writer = new BillOfMaterialsWriter(context, out)) {
    BillOfMaterials bom = new BillOfMaterials();
    bom.setId("http://test.example.com/projects/ProjectA/bom#SPDXRef-DOCUMENT");
    bom.setName("Project A Dependencies");
    bom.setSpecVersion(context.getSpecVersion());
    bom.setCreationInfo(CreationInfo.currentTool());
    writer.write(bom);
 
    Component projectA = new Component();
    projectA.setId("http://test.example.com/projects/ProjectA");
    projectA.setName("Project A");
    projectA.setVersion("2.0");
    projectA.addRelationship(Relationship.dynamicLink("https://repo1.maven.org/maven2/com/example/library-a/1.0/"));
    writer.write(projectA);
 
    Component libraryA = new Component();
    libraryA.setId("https://repo1.maven.org/maven2/com/example/library-a/1.0/");
    libraryA.setName("Library A");
    libraryA.setVersion("1.0");
    libraryA.addRelationship(Relationship.dynamicLink("uuid:123e4567-e89b-12d3-a456-426655440000"));
    libraryA.addExternalIdentifier(ExternalIdentifierBuilder.maven("com.example", "library-a", "1.0"));
    writer.write(libraryA);
 
    Component libraryB = new Component();
    libraryB.setId("uuid:123e4567-e89b-12d3-a456-426655440000");
    libraryB.setName("Library B");
    libraryB.setVersion("1.1");
    writer.write(libraryB);
}
````

In this example we have created the dependency tree:

````
Project A 2.0
`-- Library A 1.0
    `-- Library B 1.1
````

Note that because we knew what the identifier was going to be, we were able to write the project that referenced the dependency before the dependency itself. This is the nature of the graph: the order of the nodes is not as important as the identifiers used to connect them. Also note that there is no fixed template for the identifier URIs, we just use the natural identifier for the resource; if there isn't a clear "natural" identifier, we can always just fabricate one in the UUID scheme.

Also, we omitted the project node in this example. When the Hub consumes Black Duck I/O data, this means it will not be able to map the resulting code location to a Hub project.