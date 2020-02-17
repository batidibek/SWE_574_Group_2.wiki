### Description

An Annotation is a Web Resource. Typically, an Annotation has a single Body, which is a comment or other descriptive resource, and a single Target that the Body is somehow "about". The Annotation likely also has additional descriptive properties.  

Example Use Case: Alice has written a post that makes a comment about a particular web page. Her client creates an Annotation with the post as the body resource, and the web page as the target resource.  

### Model


|Term |	Type |	Description|
|------|-----|-----|
|@context| Property |The context that determines the meaning of the JSON as an Annotation. The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string.|
| id | Property |The identity of the Annotation. An Annotation must have exactly 1 IRI that identifies it.|
| type | Relationship |The type of the Annotation. An Annotation must have 1 or more types, and the Annotation class must be one of them.|
| Annotation | Class |The class for Web Annotations. The Annotation class must be associated with an Annotation using type.|
| body | Relationship |The relationship between an Annotation and its Body. There should be 1 or more body relationships associated with an Annotation but there may be 0.|
| target | Relationship |The relationship between an Annotation and its Target. There must be 1 or more target relationships associated with an Annotation.|

### Example: Basic Annotation Model

```json
{  
  "@context": "http://www.w3.org/ns/anno.jsonld",   
  "id": "http://example.org/anno1",   
  "type": "Annotation",    
  "body": "http://example.org/post1",    
  "target": "http://example.com/page1"   
}
```
