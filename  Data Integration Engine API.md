The Data Integration Engine is responsible for providing a common point of access to the distributed storage of ACTIVAGE data. It is based on the following mechanisms:
* Query orchestration
* Data source crawling
* Indexing

The following table summarizes the web information needed to access the supported services of the Data Integration Engine API:

| Attribute | Value |
| -------- | -------- |
| Base URL     | /dataIntegrationEngine     |
| Method     | POST     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /getSchema (UPV) 	<br /> /queryn (UPV) <br /> /createIndex <br /> /updateIndex <br /> /deleteIndex <br/> /getAllIndex </br> /getIndex{id}|

Each supported sub-service is described in detail below

<table>
<thead>
    <tr>
        <th>/getSchema</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Returns the schema of the ACTIVAGE data model, or of selected parts. This is useful for peeking at the schema of specific entities, or the whole data model, in order to know how to write a desired query.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "entity": { 
            "type": "string", 
            "description": "The name of an entity (or expression) whose schema to return. Can be empty to return the full schema." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
  "entity": "env_sensors"
}


                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{
    "type": "object",
    "description": "The structure of the schema for the requested entity."
}

                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "env_sensors": { 
        "type": "object", 
        "properties": { 
            "timestamp": { 
                "type": "string", 
                "description": "The measurement's timestamp." 
            }, 
            "dsID": {
                "type": "string", 
                "description": "The ID of the DS for which the measurement was taken." 
            }, 
            "unitID": { 
                "type": "string", 
                "description": "The ID of the deployment unit in which the measurement was taken." 
            }, 
            "temperature": { 
                "type": "number", 
                "description": "The measured temperature." 
            }, 
            "humidity": { 
                "type": "number", 
                "description": "The measurement humidity." 
            }, 
            "luminosity": { 
                "type": "number", 
                "description": "The measurement luminosity." 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>



<table>
<thead>
    <tr>
        <th>/query</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Submits a query to the ACTIVAGE data model and retrieves the results.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "query": { 
            "type": "string", 
            "description": "The query to submit." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "query": "select temperature, humidity from env_sensors where date > '2018-05-23' and ds = 'DS_GRC'" 
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "records": { 
            "type": "array", 
            "description": "The array of retrieved records.", 
            "items": { 
                "type": "object", 
                "description": "The data of a single record, according to its schema." 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "records": [ 
        { 
            "temperature": 27.5, 
            "humidity": 0.78 
        }, { 
            "temperature": 28.3, 
            "humidity": 0.77 
        }, { 
            "temperature": 28.5, 
            "humidity": 0.79 
        }, { 
            "temperature": 28.2, 
            "humidity": 0.78 
        }, { 
            "temperature": 27.2, 
            "humidity": 0.77 
        } 
    ] 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>/createIndex</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Creates an index for the distributed data, based on specific indexing options. The described API will be further modified after database implementation proceeds further.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "options": { 
            "type": "object", 
            "properties": { 
                "indexBy": { "
                    type": "string", 
                    "description": "The field or property by which to index the data." 
                }, 
                "parameters": { 
                    "type": "object", 
                    "description": "Any parameters that the specific index field needs in order to create the index." 
                } 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "options": { 
        "indexBy": "time_window", 
        "parameters": { 
            "windowSize": 100 
        } 
    } 
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object",
    "properties": { 
        "indexID": { 
            "type": "string", 
            "description": "A unique ID identifying the created index." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "indexID": "index_134"
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>/updateIndex</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Updates an index for the distributed data, based on specific indexing options. The described API will be further modified after database implementation proceeds further.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "options": { 
            "type": "object", 
            "properties": { 
                "indexID": { 
                    "type": "string", 
                    "description": "The unique ID of the index to update." 
                }, 
                "indexBy": { 
                    "type": "string", 
                    "description": "The field or property by which to index the data." 
                }, 
                "parameters": { 
                    "type": "object", 
                    "description": "Any parameters that the specific index field needs in order to create the index." 
                } 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "options": { 
        "indexID": "index_134", 
        "indexBy": "time_window", 
        "parameters": { 
            "windowSize": 100 
        } 
    } 
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "indexID": {
            "type": "string", 
            "description": "The unique ID identifying the updated index." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "indexID": "index_134"
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>/deleteIndex</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Deletes an index for the distributed data. The described API will be further modified after database implementation proceeds further.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "options": { 
            "type": "object", 
            "properties": { 
                "indexID": { 
                    "type": "string", 
                    "description": "The unique ID of the index to delete." 
                } 
            } 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "options": { 
        "indexID": "index_134" 
    } 
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or failure message." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "message": "The index with id 'index_134' has been deleted." 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>
