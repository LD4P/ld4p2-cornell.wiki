Here are two examples of the JSON-LD that the Discogs QA authority produces, each followed by the corresponding N3. The examples are from the [Discogs test data spreadsheet](https://docs.google.com/spreadsheets/d/1XOcmnfLm0ow0ZJMDg3l64R7CKubr7axDV4TFMNrnHMw/edit#gid=0) that lists the Sinatra 45s needing to be catalogued. The N3 was generated using the [EasyRDF Converter](http://www.easyrdf.org/converter).

The examples do not include tracklist data or any extra artists, though the second example includes two primary artists.

## Example 1 

### JSON-LD

```
{
  "@context": {
    "bibframe": "http://bibframe.org/vocab/",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#"
  },
  "@graph": [
    {
      "@id": "Work1",
      "@type": "bibframe:Work",
      "rdfs:label": "I Guess I'll Have To Dream The Rest",
      "bibframe:contribution": {
        "@id": "PrimaryContribution1"
      },
      "bibframe:genreForm": {
        "@id": "http://id.loc.gov/authorities/genreForms/gf2014027009"
      },
      "bibframe:hasInstance": {
        "@id": "Instance1"
      },
      "bibframe:hasPart": [
        {
          "@id": "Work2"
        },
        {
          "@id": "Work3"
        }
      ]
    },
    {
      "@id": "PrimaryContribution1",
      "bibframe:agent": {
        "@id": "Frank Sinatra"
      },
      "@type": "bibframe:Contribution"
    },
    {
      "@id": "http://id.loc.gov/authorities/genreForms/gf2014027009",
      "@type": "bibframe:GenreForm",
      "rdfs:label": "Popular music"
    },
    {
      "@id": "Instance1",
      "@type": "bibframe:Instance",
      "rdfs:label": "I Guess I'll Have To Dream The Rest",
      "bibframe:editionStatement": "Promo",
      "bibframe:dimensions": {
        "@id": "7 inches"
      },
      "bibframe:baseMaterial": {
        "@id": "http://vocab.getty.edu/aat/300014502"
      },
      "bibframe:carrier": {
        "@id": "http://id.loc.gov/vocabulary/carriers/sd"
      },
      "bibframe:provisionActivity": [
        {
          "@id": "ProvisionActivityDate"
        },
        {
          "@id": "ProvisionActivity1"
        },
        {
          "@id": "ProvisionActivity2"
        },
        {
          "@id": "ProvisionActivity3"
        }
      ],
      "bibframe:identifiedBy": [
        {
          "@id": "IdentifierPrimary"
        },
        {
          "@id": "Identifier1"
        },
        {
          "@id": "Identifier2"
        },
        {
          "@id": "Identifier3"
        }
      ],
      "bibframe:soundCharacteristic": [
        {
          "@id": "PlayingSpeed1"
        },
        {
          "@id": "http://id.loc.gov/vocabulary/mplayback/ste"
        },
        {
          "@id": "http://id.loc.gov/vocabulary/mplayback/mon"
        }
      ]
    },
    {
      "@id": "http://vocab.getty.edu/aat/300014502",
      "@type": "bibframe:BaseMaterial",
      "rdfs:label": "Vinyl"
    },
    {
      "@id": "http://id.loc.gov/vocabulary/carriers/sd",
      "@type": "bibframe:Carrier",
      "rdfs:label": "audio disc"
    },
    {
      "@id": "ProvisionActivityDate",
      "bibframe:date": {
        "@value": "1971",
        "@type": "xsd:date"
      },
      "@type": "bibframe:ProvisionActivity"
    },
    {
      "@id": "ProvisionActivity1",
      "bibframe:agent": {
        "@id": "TV Music Co."
      },
      "@type": "bibframe:ProvisionActivity"
    },
    {
      "@id": "ProvisionActivity2",
      "bibframe:agent": {
        "@id": "Columbia Records"
      },
      "@type": "bibframe:ProvisionActivity"
    },
    {
      "@id": "ProvisionActivity3",
      "bibframe:agent": {
        "@id": "TV Music Co."
      },
      "@type": "bibframe:ProvisionActivity"
    },
    {
      "@id": "TV Music Co.",
      "@type": "bibframe:Agent",
      "bibframe:role": [
        {
          "@id": "PA_Role1"
        },
        {
          "@id": "PA_Role3"
        }
      ]
    },
    {
      "@id": "Columbia Records",
      "@type": "bibframe:Agent",
      "bibframe:role": {
        "@id": "PA_Role2"
      }
    },
    {
      "@id": "PA_Role1",
      "@type": "bibframe:Role",
      "rdfs:label": "Label"
    },
    {
      "@id": "PA_Role2",
      "@type": "bibframe:Role",
      "rdfs:label": "Licensed From"
    },
    {
      "@id": "PA_Role3",
      "@type": "bibframe:Role",
      "rdfs:label": "Published By"
    },
    {
      "@id": "IdentifierPrimary",
      "@type": "bibframe:Identifier",
      "rdf:value": {
        "@value": "7141302",
        "@type": "xsd:integer"
      }
    },
    {
      "@id": "Identifier1",
      "@type": "bibframe:Identifier",
      "rdfs:label": "ASCAP"
    },
    {
      "@id": "Identifier2",
      "@type": "bibframe:Identifier",
      "rdfs:label": "ZSP-3842-A"
    },
    {
      "@id": "Identifier3",
      "@type": "bibframe:Identifier",
      "rdfs:label": "ZSP-3842-B"
    },
    {
      "@id": "PlayingSpeed1",
      "@type": "bibframe:PlayingSpeed",
      "rdfs:label": "45 RPM"
    },
    {
      "@id": "http://id.loc.gov/vocabulary/mplayback/ste",
      "@type": "bibframe:PlaybackChannel",
      "rdfs:label": "stereo"
    },
    {
      "@id": "http://id.loc.gov/vocabulary/mplayback/mon",
      "@type": "bibframe:PlaybackChannel",
      "rdfs:label": "mono"
    },
    {
      "@id": "Work2",
      "bibframe:duration": "2:42",
      "@type": "bibframe:Work",
      "bibframe:title": {
        "@id": "Work2Title"
      }
    },
    {
      "@id": "Work2Title",
      "@type": "bibframe:Title",
      "rdfs:label": "I Guess I'll Have To Dream The Rest"
    },
    {
      "@id": "Work3",
      "bibframe:duration": "2:42",
      "@type": "bibframe:Work",
      "bibframe:title": {
        "@id": "Work3Title"
      }
    },
    {
      "@id": "Work3Title",
      "@type": "bibframe:Title",
      "rdfs:label": "I Guess I'll Have To Dream The Rest"
    }
  ]
}
```
### N3
```
@prefix ns0: <http://bibframe.org/vocab/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

<http://njh.me/Work1>
  a <http://bibframe.org/vocab/Work> ;
  ns0:contribution <http://njh.me/PrimaryContribution1> ;
  ns0:genreForm <http://id.loc.gov/authorities/genreForms/gf2014027009> ;
  ns0:hasInstance <http://njh.me/Instance1> ;
  ns0:hasPart <http://njh.me/Work2>, <http://njh.me/Work3> ;
  rdfs:label "I Guess I'll Have To Dream The Rest"^^xsd:string .

<http://njh.me/PrimaryContribution1>
  a ns0:Contribution ;
  ns0:agent <http://njh.me/Frank Sinatra> .

<http://id.loc.gov/authorities/genreForms/gf2014027009>
  a ns0:GenreForm ;
  rdfs:label "Popular music"^^xsd:string .

<http://njh.me/Instance1>
  a ns0:Instance ;
  ns0:baseMaterial <http://vocab.getty.edu/aat/300014502> ;
  ns0:carrier <http://id.loc.gov/vocabulary/carriers/sd> ;
  ns0:dimensions <http://njh.me/7 inches> ;
  ns0:editionStatement "Promo"^^xsd:string ;
  ns0:identifiedBy <http://njh.me/IdentifierPrimary>, <http://njh.me/Identifier1>, <http://njh.me/Identifier2>, <http://njh.me/Identifier3> ;
  ns0:provisionActivity <http://njh.me/ProvisionActivityDate>, <http://njh.me/ProvisionActivity1>, <http://njh.me/ProvisionActivity2>, <http://njh.me/ProvisionActivity3> ;
  ns0:soundCharacteristic <http://njh.me/PlayingSpeed1>, <http://id.loc.gov/vocabulary/mplayback/ste>, <http://id.loc.gov/vocabulary/mplayback/mon> ;
  rdfs:label "I Guess I'll Have To Dream The Rest"^^xsd:string .

<http://njh.me/Work2>
  a ns0:Work ;
  ns0:duration "2:42"^^xsd:string ;
  ns0:title <http://njh.me/Work2Title> .

<http://njh.me/Work3>
  a ns0:Work ;
  ns0:duration "2:42"^^xsd:string ;
  ns0:title <http://njh.me/Work3Title> .

<http://vocab.getty.edu/aat/300014502>
  a ns0:BaseMaterial ;
  rdfs:label "Vinyl"^^xsd:string .

<http://id.loc.gov/vocabulary/carriers/sd>
  a ns0:Carrier ;
  rdfs:label "audio disc"^^xsd:string .

<http://njh.me/IdentifierPrimary>
  a ns0:Identifier ;
  rdf:value 7141302 .

<http://njh.me/Identifier1>
  a ns0:Identifier ;
  rdfs:label "ASCAP"^^xsd:string .

<http://njh.me/Identifier2>
  a ns0:Identifier ;
  rdfs:label "ZSP-3842-A"^^xsd:string .

<http://njh.me/Identifier3>
  a ns0:Identifier ;
  rdfs:label "ZSP-3842-B"^^xsd:string .

<http://njh.me/ProvisionActivityDate>
  a ns0:ProvisionActivity ;
  ns0:date "1971"^^xsd:date .

<http://njh.me/ProvisionActivity1>
  a ns0:ProvisionActivity ;
  ns0:agent <http://njh.me/TV Music Co.> .

<http://njh.me/ProvisionActivity2>
  a ns0:ProvisionActivity ;
  ns0:agent <http://njh.me/Columbia Records> .

<http://njh.me/ProvisionActivity3>
  a ns0:ProvisionActivity ;
  ns0:agent <http://njh.me/TV Music Co.> .

<http://njh.me/PlayingSpeed1>
  a ns0:PlayingSpeed ;
  rdfs:label "45 RPM"^^xsd:string .

<http://id.loc.gov/vocabulary/mplayback/ste>
  a ns0:PlaybackChannel ;
  rdfs:label "stereo"^^xsd:string .

<http://id.loc.gov/vocabulary/mplayback/mon>
  a ns0:PlaybackChannel ;
  rdfs:label "mono"^^xsd:string .

<http://njh.me/TV Music Co.>
  a ns0:Agent ;
  ns0:role <http://njh.me/PA_Role1>, <http://njh.me/PA_Role3> .

<http://njh.me/Columbia Records>
  a ns0:Agent ;
  ns0:role <http://njh.me/PA_Role2> .

<http://njh.me/PA_Role1>
  a ns0:Role ;
  rdfs:label "Label"^^xsd:string .

<http://njh.me/PA_Role3>
  a ns0:Role ;
  rdfs:label "Published By"^^xsd:string .

<http://njh.me/PA_Role2>
  a ns0:Role ;
  rdfs:label "Licensed From"^^xsd:string .

<http://njh.me/Work2Title>
  a ns0:Title ;
  rdfs:label "I Guess I'll Have To Dream The Rest"^^xsd:string .

<http://njh.me/Work3Title>
  a ns0:Title ;
  rdfs:label "I Guess I'll Have To Dream The Rest"^^xsd:string .
```
## Example 2

### JSON-LD
```
{
  "@context": {
    "bibframe": "http://bibframe.org/vocab/",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#"
  },
  "@graph": [
    {
      "@id": "Work1",
      "@type": "bibframe:Work",
      "rdfs:label": "Sorry / Why Remind Me",
      "bibframe:contribution": [
        {
          "@id": "PrimaryContribution1"
        },
        {
          "@id": "PrimaryContribution2"
        }
      ],
      "bibframe:genreForm": [
        {
          "@id": "http://id.loc.gov/authorities/genreForms/gf2014026879"
        },
        {
          "@id": "http://id.loc.gov/authorities/genreForms/gf2014027009"
        }
      ],
      "bibframe:hasInstance": {
        "@id": "Instance1"
      }
    },
    {
      "@id": "PrimaryContribution1",
      "@type": "bibframe:Contribution",
      "bibframe:agent": "Frank Sinatra"
    },
    {
      "@id": "PrimaryContribution2",
      "@type": "bibframe:Contribution",
      "bibframe:agent": "The Modernaires"
    },
    {
      "@id": "http://id.loc.gov/authorities/genreForms/gf2014026879",
      "@type": "bibframe:GenreForm",
      "rdfs:label": "Jazz"
    },
    {
      "@id": "http://id.loc.gov/authorities/genreForms/gf2014027009",
      "@type": "bibframe:GenreForm",
      "rdfs:label": "Popular music"
    },
    {
      "@id": "Instance1",
      "rdfs:label": "Sorry / Why Remind Me",
      "@type": "bibframe:Instance",
      "bibframe:dimensions": {
        "@id": "7 inches"
      },
      "bibframe:carrier": {
        "@id": "http://id.loc.gov/vocabulary/carriers/sd"
      },
      "bibframe:baseMaterial": {
        "@id": "http://vocab.getty.edu/aat/300014502"
      },
      "bibframe:soundCharacteristic": {
        "@id": "PlayingSpeed1"
      },
      "bibframe:provisionActivity": [
        {
          "@id": "ProvisionActivityDate"
        },		
        {
          "@id": "ProvisionActivity1"
        }
      ],
      "bibframe:identifiedBy": [
        {
          "@id": "IdentifierPrimary"
        },
        {
          "@id": "Identifier1"
        },
        {
          "@id": "Identifier2"
        }
      ]
    },
    {
      "@id": "http://id.loc.gov/vocabulary/carriers/sd",
      "@type": "bibframe:Carrier",
      "rdfs:label": "audio disc"
    },
    {
      "@id": "http://vocab.getty.edu/aat/300014502",
      "@type": "bibframe:BaseMaterial",
      "rdfs:label": "Vinyl"
    },
    {
      "@id": "PlayingSpeed1",
      "@type": "bibframe:PlayingSpeed",
      "rdfs:label": "33 1/3 RPM"
    },
    {
      "@id": "IdentifierPrimary",
      "@type": "bibframe:Identifier",
      "rdf:value": {
        "@value": "11620608",
        "@type": "xsd:integer"
      }
    },
    {
      "@id": "Identifier1",
      "rdfs:label": "ZLP 1892 1A",
      "@type": "bibframe:Identifier"
    },
    {
      "@id": "Identifier2",
      "rdfs:label": "ZLP 1893 10",
      "@type": "bibframe:Identifier"
    },
    {
      "@id": "ProvisionActivityDate",
      "@type": "bibframe:ProvisionActivity",
      "bibframe:date": {
        "@value": "1950",
        "@type": "xsd:date"
      }
    },
    {
      "@id": "ProvisionActivity1",
      "@type": "bibframe:ProvisionActivity",
      "bibframe:agent": {
        "@id": "Columbia"
      }
    },
    {
      "@id": "Columbia",
      "bibframe:role": {
        "@id": "Role1"
      },
      "@type": "bibframe:Agent"
    },
    {
      "@id": "Role1",
      "rdfs:label": "Label",
      "@type": "bibframe:Role"
    }
  ]
}
```
### N3
```
@prefix ns0: <http://bibframe.org/vocab/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

<http://njh.me/Work1>
  a <http://bibframe.org/vocab/Work> ;
  ns0:contribution <http://njh.me/PrimaryContribution1>, <http://njh.me/PrimaryContribution2> ;
  ns0:genreForm <http://id.loc.gov/authorities/genreForms/gf2014026879>, <http://id.loc.gov/authorities/genreForms/gf2014027009> ;
  ns0:hasInstance <http://njh.me/Instance1> ;
  rdfs:label "Sorry / Why Remind Me"^^xsd:string .

<http://njh.me/PrimaryContribution1>
  a ns0:Contribution ;
  ns0:agent "Frank Sinatra"^^xsd:string .

<http://njh.me/PrimaryContribution2>
  a ns0:Contribution ;
  ns0:agent "The Modernaires"^^xsd:string .

<http://id.loc.gov/authorities/genreForms/gf2014026879>
  a ns0:GenreForm ;
  rdfs:label "Jazz"^^xsd:string .

<http://id.loc.gov/authorities/genreForms/gf2014027009>
  a ns0:GenreForm ;
  rdfs:label "Popular music"^^xsd:string .

<http://njh.me/Instance1>
  a ns0:Instance ;
  ns0:baseMaterial <http://vocab.getty.edu/aat/300014502> ;
  ns0:carrier <http://id.loc.gov/vocabulary/carriers/sd> ;
  ns0:dimensions <http://njh.me/7 inches> ;
  ns0:identifiedBy <http://njh.me/IdentifierPrimary>, <http://njh.me/Identifier1>, <http://njh.me/Identifier2> ;
  ns0:provisionActivity <http://njh.me/ProvisionActivityDate>, <http://njh.me/ProvisionActivity1> ;
  ns0:soundCharacteristic <http://njh.me/PlayingSpeed1> ;
  rdfs:label "Sorry / Why Remind Me"^^xsd:string .

<http://vocab.getty.edu/aat/300014502>
  a ns0:BaseMaterial ;
  rdfs:label "Vinyl"^^xsd:string .

<http://id.loc.gov/vocabulary/carriers/sd>
  a ns0:Carrier ;
  rdfs:label "audio disc"^^xsd:string .

<http://njh.me/IdentifierPrimary>
  a ns0:Identifier ;
  rdf:value 11620608 .

<http://njh.me/Identifier1>
  a ns0:Identifier ;
  rdfs:label "ZLP 1892 1A"^^xsd:string .

<http://njh.me/Identifier2>
  a ns0:Identifier ;
  rdfs:label "ZLP 1893 10"^^xsd:string .

<http://njh.me/ProvisionActivityDate>
  a ns0:ProvisionActivity ;
  ns0:date "1950"^^xsd:date .

<http://njh.me/ProvisionActivity1>
  a ns0:ProvisionActivity ;
  ns0:agent <http://njh.me/Columbia> .

<http://njh.me/PlayingSpeed1>
  a ns0:PlayingSpeed ;
  rdfs:label "33 1/3 RPM"^^xsd:string .

<http://njh.me/Columbia>
  a ns0:Agent ;
  ns0:role <http://njh.me/Role1> .

<http://njh.me/Role1>
  a ns0:Role ;
  rdfs:label "Label"^^xsd:string .
```
