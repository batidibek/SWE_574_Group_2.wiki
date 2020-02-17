**Activity Streams** is a data format for encoding and transferring activity/event metadata.
The current (2.0+) version of the spec is JSON-based.

In the most basic sense, an "Activity" is a semantic description of an action. It is the goal of this specification to provide a JSON-based syntax that is sufficient to express metadata about activities in a rich, human-friendly but machine-processable and extensible manner. This can include constructing natural-language descriptions or visual representations about the activity, associating actionable information with various types of objects, communicating or recording activity logs, or delegation of potential actions to other applications. 

An Activity Streams Document is a JSON document whose root value is an Activity Streams Object of any type, including a Collection, and whose MIME media type is " application/activity+json". 

Activity Streams 2.0 documents must be serialized using the UTF-8 character encoding. 

Implementations producing Activity Streams 2.0 documents should include a @context property with a value that includes a reference to the normative Activity Streams 2.0 JSON-LD @context definition 

## Attributes Used

**Core**
1. actor
1. author
1. content
1. displayName
1. entry
1. generator
1. id
1. image
1. items
1. itemsPerPage
1. objectType
1. provider
1. published
1. replies
1. startIndex
1. summary
1. target
1. title
1. totalResults
1. updated
1. url
1. verb

**OpenSocial extensions**

1. context
1. embed
1. gadget
1. summary
1. topAppUrl (connections extension?)

**Connections extensions**

1. actionable
1. broadcast
1. canUnFollow
1. connections
1. rollupid
1. saved


## Examples

* Expresses the statement 'http://www.test.example/martin' created 'http://example.org/foo.jpg'. No additional detail is given.

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin created an image",
  "type": "Create",
  "actor": "http://www.test.example/martin",
  "object": "http://example.org/foo.jpg"
}
```

* Expresses the statement "Martin Smith added an article to the blog 'Martin's Blog' at 3:04 PM UTC on February 10, 2015." Some additional details about the article, actor and target blog are given using properties defined by the Activity Streams 2.0 Vocabulary.

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin added an article to his blog",
  "type": "Add",
  "published": "2015-02-10T15:04:55Z",
  "actor": {
   "type": "Person",
   "id": "http://www.test.example/martin",
   "name": "Martin Smith",
   "url": "http://example.org/martin",
   "image": {
     "type": "Link",
     "href": "http://example.org/martin/image.jpg",
     "mediaType": "image/jpeg"
   }
  },
  "object" : {
   "id": "http://www.test.example/blog/abc123/xyz",
   "type": "Article",
   "url": "http://example.org/blog/2011/02/entry",
   "name": "Why I love Activity Streams"
  },
  "target" : {
   "id": "http://example.org/blog/",
   "type": "OrderedCollection",
   "name": "Martin's Blog"
  }
}
```

## Activity Vocabulary
[The Activity Streams 2.0 Core Syntax](https://www.w3.org/TR/activitystreams-core/) defines the JSON syntax for Activity Streams. 

The Activity Streams 2.0 Vocabulary defines a set of abstract types and properties that describe past, present and future Activities. The vocabulary is defined in two parts:

1. A Core set of properties describing the generalized structure of an Activity; and
1. An Extended set of properties that cover specific types of Activities and Artifacts common to many social Web application systems.

## Core Types

**Object**

Describes an object of any kind. The Object type serves as the base type for most of the other kinds of objects defined in the Activity Vocabulary, including other Core types such as `Activity`, `IntransitiveActivity`, `Collection `and `OrderedCollection`.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Object",
  "id": "http://www.test.example/object/1",
  "name": "A Simple, non-specific object"
}
```
**Link**
A Link is an indirect, qualified reference to a resource identified by a URL.  Many of the properties defined by the Activity Vocabulary allow values that are either instances of `Object `or `Link`. When a `Link `is used, it establishes a qualified relation connecting the subject (the containing object) to the resource identified by the `href`. Properties of the `Link `are properties of the reference as opposed to properties of the resource.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Link",
  "href": "http://example.org/abc",
  "hreflang": "en",
  "mediaType": "text/html",
  "name": "An example link"
}
```

**Activity**
An Activity is a subtype of `Object `that describes some form of action that may happen, is currently happening, or has already happened. The `Activity `type itself serves as an abstract base type for all types of activities. It is important to note that the `Activity `type itself does not carry any specific semantics about the kind of action being taken.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Activity",
  "summary": "Sally did something to a note",
  "actor": {
    "type": "Person",
    "name": "Sally"
  },
  "object": {
    "type": "Note",
    "name": "A Note"
  }
}
```

**IntransitiveActivity**
Instances of `IntransitiveActivity `are a subtype of `Activity `representing intransitive actions. The `object `property is therefore inappropriate for these activities.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Travel",
  "summary": "Sally went to work",
  "actor": {
    "type": "Person",
    "name": "Sally"
  },
  "target": {
    "type": "Place",
    "name": "Work"
  }
}
```

**Collection**
A `Collection `is a subtype of `Object `that represents ordered or unordered sets of `Object `or `Link `instances.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Sally's notes",
  "type": "Collection",
  "totalItems": 2,
  "items": [
    {
      "type": "Note",
      "name": "A Simple Note"
    },
    {
      "type": "Note",
      "name": "Another Simple Note"
    }
  ]
}
```

**OrderedCollection**

A subtype of `Collection `in which members of the logical collection are assumed to always be strictly ordered.

Example 

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Sally's notes",
  "type": "OrderedCollection",
  "totalItems": 2,
  "orderedItems": [
    {
      "type": "Note",
      "name": "A Simple Note"
    },
    {
      "type": "Note",
      "name": "Another Simple Note"
    }
  ]
}
```

**CollectionPage**

Used to represent distinct subsets of items from a `Collection`.

Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Page 1 of Sally's notes",
  "type": "CollectionPage",
  "id": "http://example.org/foo?page=1",
  "partOf": "http://example.org/foo",
  "items": [
    {
      "type": "Note",
      "name": "A Simple Note"
    },
    {
      "type": "Note",
      "name": "Another Simple Note"
    }
  ]
}
```

**OrderedCollectionPage**

Used to represent ordered subsets of items from an `OrderedCollection`. 


Example

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Page 1 of Sally's notes",
  "type": "OrderedCollectionPage",
  "id": "http://example.org/foo?page=1",
  "partOf": "http://example.org/foo",
  "orderedItems": [
    {
      "type": "Note",
      "name": "A Simple Note"
    },
    {
      "type": "Note",
      "name": "Another Simple Note"
    }
  ]
}
```
