## Agent

- profile
- credentials
- relationships
- relationshipTypes

### AgentProfile

- name
- description
- image

### AgentCredential

### AgentRelationship

- relationshipType
- source
- target

### AgentRelationshipType

- name
- description

## Resource

- location (or maybe instead we model "changes of location" once a resource is created)
- name
- description
- image
- resourceType
- quantity

### ResourceType

- name
- description
- image
- items (json array)
  - resourceType
  - quantity

example: a carton of 12 eggs

### Quantity

- value
- unit (each, kg, ...)

## Offering

- offerings
- resource(Type) 
- priceSpecifications

### PriceSpecification

- minimum
- price
- currency