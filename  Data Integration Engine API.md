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
| Sub-services |  /getSchema 	<br /> /query <br /> /querytranslation <br /> /createIndex <br /> /updateIndex <br /> /deleteIndex <br/> /getAllIndex <br/> /getIndex{id}|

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
  "entity": "Observation"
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
    "Observation": {
        "type": "object",
        "properties": {
            "senderPlatform": {
                "type": "string",
                "description": "Id of the sender IoT platform"
            },
            "conversationId": {
                "type": "string",
                "description": "Id of the subscription"
            },
            "hasResult": {
                "type": "string",
                "description": "Result"
            },
            "featureOfInterest": {
                "type": "string",
                "description": "Feature of interest"
            },
            "observedProperty": {
                "type": "string",
                "description": "Type of measurement"
            },
            "phenomenonTime": {
                "type": "string",
                "description": "Timestamp"
            },
            "resultTime": {
                "type": "string",
                "description": "Date and time of the measurement"
            },
            "madeBysensor": {
                "type": "string",
                "description": "Id of the sensor"
            },
            "hasLocation": {
                "type": "string",
                "description": "Id of the location"
            },
            "ioTDeviceId": {
                "type": "string",
                "description": "Id of the device that hosts the sensor"
            },
            "featuresOfInterest": {
                "type": "string",
                "description": "Features of interest"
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
        <td>Submits a query to the Data Lake and retrieves the results.</td>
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
	"deviceID": {
		"type": "array",
		"description": "Device types of interest",
		"items": {
			"type": "string",
			"description": "A device type"
		}
	},
	"deviceType": {
		"type": "array",
		"description": "Device identifiers of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a device"
		}
	},
	"startDate": {
		"type": "string",
		"description": "Start date"
	},
	"endDate": {
		"type": "string",
		"description": "End date"
	},
	"platform": {
		"type": "array",
		"description": "Platforms of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a platform's historical data web service"
		}
	},
	"ds": {
		"type": "array",
		"description": "DSs of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a DS historical data web service"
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
    "deviceType": ["motionSensor"],
    "startDate": "2018-02-01T00:00:00.000Z",
    "endDate": "2018-06-01T00:00:00.000Z",
    "platform": ["universAAL"]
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
            "@graph": [
                {
                    "@graph": [
                        {
                            "@id": "msg:meta/42b89c38-75ff-4cfe-bc9a-2d9b3fc6589e",
                            "msg:SenderPlatformId": {
                                "@id": "InterIoT:platforms/uaal-greece"
                            },
                            "msg:conversationID": "conv495bc434-bf3f-4781-aef6-c11a6c2ccabf",
                            "msg:dateTimeStamp": "2019-04-03T16:04:20.215+02:00",
                            "msg:messageID": "msgc0dcc385-fa55-4e6e-b5c0-04d0f9d157ae",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": [
                                {
                                    "@id": "msg:meta"
                                },
                                {
                                    "@id": "msg:Observation"
                                }
                            ]
                        }
                    ],
                    "@id": "msg:metadata"
                },
                {
                    "@graph": [
                        {
                            "@id": "_:b0",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": {
                                "@id": "http://www.w3.org/2006/time#TimePosition"
                            },
                            "http://www.w3.org/2006/time#numericPosition": {
                                "@type": "http://www.w3.org/2001/XMLSchema#decimal",
                                "@value": "1533115680000"
                            }
                        },
                        {
                            "@id": "_:b1",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": {
                                "@id": "http://www.w3.org/2006/time#Instant"
                            },
                            "http://www.w3.org/2006/time#inTimePosition": {
                                "@id": "_:b0"
                            }
                        },
                        {
                            "@id": "http://ontology.universAAL.org/Context.owl#controller",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": {
                                "@id": "http://ontology.universAAL.org/Context.owl#ContextProviderType"
                            }
                        },
                        {
                            "@id": "http://ontology.universAAL.org/Device.owl#Detected",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": [
                                {
                                    "@id": "sosa:Sensor"
                                },
                                {
                                    "@id": "iiot:IoTDevice"
                                },
                                {
                                    "@id": "http://ontology.universAAL.org/Device.owl#MotionValue"
                                }
                            ]
                        },
                        {
                            "@id": "http://ontology.universAAL.org/InterIoT.owl#2d5960a0-76d2-47e6-837f-5e2897d51b6c",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": {
                                "@id": "http://ontology.universAAL.org/Device.owl#MotionSensor"
                            },
                            "sosa:isHostedBy": {
                                "@id": "http://ontology.universaal.org/ActivageOntology.owl#ZWaveContextPublisher"
                            }
                        },
                        {
                            "@id": "http://ontology.universaal.org/ActivageOntology.owl#ZWaveContextPublisher",
                            "http://ontology.universAAL.org/Context.owl#hasType": {
                                "@id": "http://ontology.universAAL.org/Context.owl#controller"
                            },
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": [
                                {
                                    "@id": "sosa:Platform"
                                },
                                {
                                    "@id": "InterIoT:medex#Gauge"
                                }
                            ]
                        },
                        {
                            "@id": "urn:org.universAAL.middleware.context.rdf:ContextEvent#_:7f0001013c30a961:eaf",
                            "http://www.w3.org/1999/02/22-rdf-syntax-ns#type": {
                                "@id": "sosa:Observation"
                            },
                            "sosa:hasResult": {
                                "@id": "http://ontology.universAAL.org/Device.owl#Detected"
                            },
                            "sosa:madeBySensor": {
                                "@id": "http://ontology.universAAL.org/InterIoT.owl#2d5960a0-76d2-47e6-837f-5e2897d51b6c"
                            },
                            "sosa:phenomenonTime": {
                                "@id": "_:b1"
                            }
                        }
                    ],
                    "@id": "msg:payload"
                }
            ],
            "@context": {
                "msg": "http://inter-iot.eu/message/",
                "iiotex": "http://inter-iot.eu/GOIoTPex#",
                "geosparql": "http://www.opengis.net/ont/geosparql#",
                "iiot": "http://inter-iot.eu/GOIoTP#",
                "InterIoT": "http://inter-iot.eu/",
                "ssn": "http://www.w3.org/ns/ssn/",
                "sosa": "http://www.w3.org/ns/sosa/"
            }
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
        <th>/querytranslation</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Converts a query to the data lake into a series of calls to the historical data webservices.</td>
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
	"deviceID": {
		"type": "array",
		"description": "Device types of interest",
		"items": {
			"type": "string",
			"description": "A device type"
		}
	},
	"deviceType": {
		"type": "array",
		"description": "Device identifiers of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a device"
		}
	},
	"startDate": {
		"type": "string",
		"description": "Start date"
	},
	"endDate": {
		"type": "string",
		"description": "End date"
	},
	"platform": {
		"type": "array",
		"description": "Platforms of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a platform's historical data web service"
		}
	},
	"ds": {
		"type": "array",
		"description": "DSs of interest",
		"items": {
			"type": "string",
			"description": "The unique identifier of a DS historical data web service"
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
    "deviceType": ["motionSensor"],
    "startDate": "2018-02-01T00:00:00.000Z",
    "endDate": "2018-06-01T00:00:00.000Z",
    "platform": ["universAAL", "independent"]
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
  "type": "array",
  "description": "Calls to the the historical data web services",
  "items": {
      "type": "object",
      "properties": {
          "url": {
              "type": "string",
              "description": "URL for calling the web service with the given parameters"
          },
          "headers": {
              "type": "object",
              "description": "HTTP headers needed for the web service call"
          }
    	
  }
}

                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>

[
	{
        "url": "http://examplewebservice.com/measurements/all?deviceType=motionSensor&startDate=2018-02-01T00%3A00%3A00.000Z&endDate=2018-06-01T00%3A00%3A00.000Z",
        "headers": {
            "Authentication": "Basic QWxhZGRpbjpPcGVuU2VzYW1l"
        }
    },
	{
        "url": "http://independentdatastorage.com/independentStorage/select?db=independent&table=motionSensor&query=SELECT%2B*%2BFROM%2B%2522independent%2522%2BWHERE%2Btime%2B%253E%253D%2B%2527Thu%2BFeb%2B01%2B00%253A00%253A00%2BCET%2B2018%2527%2BAND%2Btime%2B%253C%253D%2B%2527Fri%2BJun%2B01%2B00%253A00%253A00%2BCEST%2B2018%2527",
		"headers": {}
    }
]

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
