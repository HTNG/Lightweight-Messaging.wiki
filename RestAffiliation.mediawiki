= Affiliation =
An affiliation is a means of describing a relationship between people or organizations

== Attributes ==
;PersonID
:Identifies a unique person
;Relationship
:describes the relationship between the person and the organization
;OrganizationID
:Identifies a unique organization
;InverseRelationship
:describes the reverse relationship
;details
:describes information about the relationship, like member number

== References ==
None

== Example JSON ==
 {
    "personID": "xmp-20770",
    "relationship": "is member of",
    "companyID": "AAA",
    "inverseRelationship": "has member",
    "details : { "memberNumber":"202-12345-1234-2" }
 }