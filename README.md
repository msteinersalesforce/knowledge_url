# knowledge_url

Every time you publish a Salesforce knowledge record it creates a new Knowledge Article Version record with a new and unique ID, which breaks any references to that link.  This is a custom formula field for the Salesforce Knowledge object that creates a persistent static URL for the record regardless of the version based on the URL Name field.
