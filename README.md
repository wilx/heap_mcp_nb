# Java Heap Dump MCP Server

A Model Context Protocol (MCP) server for analyzing Java heap dump files (.hprof). Provides tools that allow AI assistants to analyze Java heap dumps through a standardized MCP interface, backed by the NetBeans Profiler library.

## Features

- **Load Heap Dumps** - Parse and load .hprof heap dump files
- **Class Analysis** - Browse classes sorted by instance count/size, search by exact name, regex, or BM25 full-text ranking
- **Instance Analysis** - Get instance details with field values, paginate through instances by class, compute retained size (separate tool to isolate costly computation)
- **Duplicate String Analysis** - Group equal strings and rank them by count or associated shallow footprint
- **References** - Get all references to an instance with pagination
- **GC Root Analysis** - View garbage collection roots with pagination
- **Heap Summary & Properties** - Get overview statistics and JVM system properties from the heap dump
- **OQL Support** - Execute Object Query Language queries on the heap
- **Spring AI MCP Server** - Tools are registered through Spring AI MCP annotations and exposed over STDIO by default
- **Structured Output Schemas** - Typed tools advertise JSON schemas with field descriptions for structured MCP clients

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      MCP Client (AI)                        │
└─────────────────────────┬───────────────────────────────────┘
                          │ MCP Protocol (JSON-RPC)
┌─────────────────────────▼───────────────────────────────────┐
│              Spring Boot / Spring AI MCP Server             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              HeapDumpTools (MCP Adapter)            │    │
│  └─────────────────────────┬───────────────────────────┘    │
└────────────────────────────┼────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                 HeapDumpService (Core)                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         NetBeans Profiler Heap Analysis API          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Available Tools

| Tool | Description |
|------|-------------|
| `load_heap` | Load a .hprof heap dump file and return its summary |
| `get_summary` | Get heap summary statistics |
| `get_classes_by_max_instances_count` | List classes sorted by instance count descending (paginated, defaults 0-50) |
| `get_classes_by_max_instances_size` | List classes sorted by total instance size descending (paginated, defaults 0-50) |
| `get_class_by_name` | Get class details by fully qualified name (fields, static fields, superclass) |
| `get_class_by_id` | Get class details by internal class ID |
| `get_classes_by_regexp` | Search classes matching a regular expression (paginated, defaults 0-50) |
| `search_classes` | Rank classes using BM25 over class names, superclass names, field names, and field types (defaults to 25 results starting at offset 0). Splits CamelCase and snake_case and filters stopwords |
| `get_instances` | Paginate through instances of a class by class name (defaults 0-10) |
| `get_duplicate_strings` | Group exact duplicate strings and sort by `total_bytes` or `duplicate_count` (paginated, escaped preview defaults to 200 characters) |
| `get_duplicate_string_backing_arrays` | Drill into one duplicate string group by `representative_id`, returning each unique backing array and the String instance IDs that reference it |
| `get_instance_by_id` | Get instance details including class, shallow size, field values, and object references |
| `get_instance_retained_size` | Compute retained size of an instance by ID (separate from `get_instance_by_id` since retained size computation is costly and may fail) |
| `get_biggest_objects` | Find largest objects by retained size, up to the required `limit` |
| `get_all_references` | Get incoming field and array-element references to an instance, including the referring object and field name or array index (paginated) |
| `get_gc_roots` | View GC root references with pagination (defaults 0-50), including kind and instance info |
| `get_system_properties` | Access JVM system properties captured in the heap dump |
| `execute_oql` | Execute OQL queries and return structured rows (defaults to 100 rows) |
| `analyze_heap_dump` | Load a heap dump and return the top classes by instance count as a text report (defaults to 10 classes) |

For tools that take `from` and `to`, `from` is a zero-based inclusive offset and `to` is exclusive. IDs passed to tools are strings containing decimal or hexadecimal values.

## Requirements

- Java 21 or later
- Maven 3.6.3 or later to build from source

## Installing

To run the version described here, [build the JAR from this checkout](#building). The upstream project publishes prebuilt JARs on its [releases page](https://github.com/32kda/heap_mcp_nb/releases).

## Building

```bash
mvn clean package
```

This creates an executable Spring Boot JAR at `target/heap_mcp_nb-0.0.3.jar`.

## Running

### As MCP Server (STDIO)

```bash
java -jar target/heap_mcp_nb-0.0.3.jar
```

The server is a Spring Boot application using Spring AI MCP server auto-configuration. It communicates via STDIO by default, compatible with MCP clients such as Codex.

### Configuration

#### For OpenCode

In OpenCode v2, add the following local server to `opencode.json`. Replace the JAR path with the absolute path on your machine. See the [OpenCode MCP documentation](https://opencode.ai/docs/mcp-servers/) for configuration details.

```json
{
  "mcp": {
    "servers": {
      "heap-analyzer": {
        "type": "local",
        "command": ["java", "-jar", "/absolute/path/to/heap_mcp_nb-0.0.3.jar"]
      }
    }
  }
}
```

#### For Claude Desktop

Add the server to `claude_desktop_config.json` and use the absolute path to the JAR.

```json
{
  "mcpServers": {
    "heap-analyzer": {
      "command": "java",
      "args": ["-jar", "/absolute/path/to/heap_mcp_nb-0.0.3.jar"]
    }
  }
}
```

### Running Tests

```bash
mvn test
```

To run specific tests:

```bash
mvn test -Dtest=HeapDumpMcpTest
mvn test -Dtest=McpClientIntegrationTest
```

## Usage Examples

In an MCP client, give the assistant the path to a `.hprof` file and ask it to identify potential problems in the dump.

### Typical Workflow

```
1. load_heap(file_path="dump.hprof")       → Load the dump
2. get_summary()                            → Overview statistics
3. get_classes_by_max_instances_count()     → Top classes by count
4. get_class_by_name(name="com.example.MyLeakyClass")  → Inspect a suspicious class
5. get_duplicate_strings(sort_by="total_bytes") → Find repeated string values and representative IDs
6. get_duplicate_string_backing_arrays(representative_id="12345") → List unique backing arrays for one duplicate string group
7. get_instances(class_name="com.example.MyLeakyClass", from=0, to=5)  → Browse instances
8. get_instance_by_id(id="12345")           → Inspect a specific instance and its shallow size
9. get_instance_retained_size(id="12345")   → Compute retained size (costly, separate call)
10. get_all_references(id="12345")          → Find what holds this instance
```

`get_duplicate_strings` reports raw shallow bytes associated with the String objects and their distinct backing arrays. Within one duplicate-string group, backing arrays are deduplicated before contributing to `backingArrayShallowBytes` and `totalShallowBytes`. These figures are not retained size or estimated savings. Backing arrays shared by legacy substring spans can appear in more than one value group, so totals across rows are not necessarily additive. Use `get_duplicate_string_backing_arrays` with a row's `representativeInstanceId` as `representative_id` to list the unique backing arrays and the String instance IDs that reference them.

### Tool Response Format

Most typed tools return structured MCP content and advertise JSON output schemas. For example, `get_duplicate_strings` returns an object with fields such as `items`, `totalGroups`, `stringsScanned`, `decodingFailures`, and pagination metadata. Each `items` entry includes fields such as `value`, `occurrenceCount`, `representativeInstanceId`, and shallow-byte totals.

`execute_oql` returns structured rows with fields such as `kind`, `displayValue`, `instanceId`, `className`, `arrayLength`, and `arrayPreview`, depending on whether the row is a scalar value, heap instance, string, or primitive array.

Instance details returned by `get_instance_by_id`, and object instance rows returned by `execute_oql`, expose `fields` as structured entries. Each field entry includes metadata such as `name`, `declaredType`, `kind`, `value`, `referencedInstanceId`, `referencedClassName`, `arrayLength`, and `arrayPreview`.

`analyze_heap_dump` remains a text response because it is a one-shot summary report.

## Spring AI Tool Registration

Tools are defined in `HeapDumpTools` with Spring AI MCP annotations:

```java
@McpTool(name = "get_summary", title = "Get Heap Summary",
    description = "Returns the summary of the loaded heap.",
    generateOutputSchema = true)
public McpDtos.HeapSummaryDto getSummary() {
    return McpDtos.HeapSummaryDto.from(heapDumpService.getSummary());
}
```

Input parameters use `@McpToolParam` for names, required flags, and descriptions. `@Schema` is used for constraints and defaults on inputs, and for field descriptions on structured output DTOs.

## Dependencies

The [POM](pom.xml) imports the Spring Boot and Spring AI BOMs. Spring Boot also manages the JUnit version.

- **Spring Boot** (4.2.0) - Application runtime and executable JAR packaging
- **org.springframework.ai:spring-ai-starter-mcp-server** (2.1.0) - Spring AI MCP server auto-configuration
- **io.modelcontextprotocol.sdk:mcp** (2.2.0) - MCP Java SDK client/server types
- **org.netbeans.modules:org-netbeans-lib-profiler** (RELEASE320) - Heap analysis
- **org.netbeans.modules:org-netbeans-modules-profiler-oql** (RELEASE320) - OQL engine
- **org.openjdk.nashorn:nashorn-core** (15.7) - JavaScript engine for OQL
- **com.carrotsearch:hppc** (0.13.0) - Memory-efficient primitive collections
- **com.github.ben-manes.caffeine:caffeine** (3.3.1) - Bounded in-memory caches
- **org.apache.commons:commons-lang3** (3.22.0) - General utilities
- **JUnit Jupiter** (6.1.3) - Testing framework
- **org.mockito:mockito-core** (5.23.0) - Test mocks

## License

MIT License
