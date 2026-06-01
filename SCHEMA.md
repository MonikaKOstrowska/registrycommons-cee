# Data Schema

## Nodes

- Company: name, registration_number, legal_form, status, address
- Person: name, role
- Address: street, city, country, postal_code

## Relationships

- OWNS (Person/Company → Company)
- MANAGES (Person → Company)
- REGISTERED_AT (Company → Address)

## Provenance fields

Every record includes:
- source: registry name
- endpoint: API URL used
- retrieved_at: timestamp
- registry_version: where available
- transformation: normalisation steps applied
