# GameVault CRM — Entity Relationship Diagram (Draft)

> Phase 1 build hone ke baad isko actual diagram (Lucidchart / draw.io / sf schema view) se replace karenge.

## Core entities
- Game__c (catalog core)
- Platform__c, Genre__c, Developer__c, Publisher__c (lookup/M:N targets)
- Game_Platform__c, Game_Genre__c, Game_Developer__c (junctions)
- User_Profile__c (the gamer)
- Library_Entry__c, Wishlist_Entry__c, Review__c, Achievement__c, Transaction__c
- Game_Release__c, Price_Deal__c
- Integration_Log__c, Application_Log__c (standalone, no master-detail)

## Relationship summary
- Game__c → Publisher__c : lookup (publisher independent)
- Game__c ↔ Platform__c / Genre__c / Developer__c : via junction objects (2× master-detail each)
- Review__c → Game__c : master-detail (enables roll-up Average_Rating__c)
- Library_Entry__c / Wishlist_Entry__c / Transaction__c → User_Profile__c : master-detail (cascade delete, GDPR)
- Library_Entry__c / Wishlist_Entry__c / Review__c / Transaction__c / Achievement__c → Game__c : lookup
- Integration_Log__c / Application_Log__c : standalone (must survive transaction rollback)