# BizVR ER Diagram
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/6577be43-7708-4482-9b49-9c1ec9e9b06d)

## Mermaid Code
```
erDiagram
    user ||--o{ WORKSPACE  : "user has one or more CATALOG entry where ownerid=user.logonid"
    WORKSPACE ||--o{ PROJECT : "workspace has zero or more asset where asset.type = BIZ-VR-PROJECT and asset.Spaceid = catalog.id  "
    PROJECT ||..o{ DECISION : "project has zero or more more asset where asset.type=ASSET-DECISION-TABLE and asset.Owner=project.id"
    DECISION ||..o{ TABLE : "decision has zero or more assets where asset.type=ASSET-TABLE and asset.owner=decision.id"       
    %%TABLE ||..o{ RULE : "has zero or more rules in the fldContent property of the ASSET-TABLE" 
    %%RULE ||..o{ CONDITION
    %%RULE ||..o{ ACTION
```

## Mermaid UML Diagram
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/e34157e4-6e6e-459a-b27c-ca60c00f2f71)


![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/8889c7ba-73d7-4308-a91e-75908a823ffe)
```
classDiagram 
    class CATALOG {
        fldCreatedAct 
        fldCreatedDate
        fldDescription 
        fldModifiedAct 
        fldModifiedDate 
        fldName 
        fldOwner 
        fldPartition 
        fldTitle 
        id 
        type 
    }

    class ASSET {
        fldContent fldContent
        fldCreatedAct 
        fldCreatedDate 
        fldDesc 
        fldModifiedAct 
        fldModifiedDate 
        fldName 
        fldOwner 
        fldTitle 
        fldType 
        id 
        path 
    }

    class fldContent {
        loki 
        decTableId 
        decisionType 
        desc 
        doc 
        id 
        meta meta
        name 
        parent 
        path 
        rule rule
        title 
        type 
    }

    class meta {
        created 
        revision 
        version 
    }

    class rule {
        action List
        condition List
    }

   %% CATALOG-->ASSET
    ASSET --> fldContent
    fldContent --> meta
    fldContent --> rule
```   