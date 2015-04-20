This project used as source files the [FP7 projects extract](https://open-data.europa.eu/en/data/dataset/cordisfp7projects/resource/ad30f0d8-d528-48c5-9b5e-094288944f51) and the [FP7 organisations](https://open-data.europa.eu/en/data/dataset/cordisfp7projects/resource/0c211271-f36e-4e72-bdf6-ecff371a8306) files. While FP7 data are interesting, working on them we found room for improvement. We recommend the European Commission's open data portal admins do the following:

1. store the data in non-proprietary format. Excel, really? JSON would be great, but even CSV is an improvement.
2. include a field for each recipient's PIC code. Now organisations are identified by a text field, and there are many, MANY mistakes and inconsistencies in how text fields are filled. Fore the same entity, you will often have ten or more variants (Some Company, SomeCompany, Some Company Ltd, Some Company Ltd., SOME COMPANY, Some Comprany...). Failure to do so implies – like it did for us – long and tedious hours of reconciliation with OpenRefine to obtain data that are minimally meaningful. 
2. include a field for the nature of the organisation: university, corporation, NGO, etc.
3. include the amount of the EC contributions allocated to each partner in the consortium, not just the overall contribution to the project.

All three moves are extremely simple and cheap – the EC does, after all, have access to the raw data – but they would improve dramatically the re-usability of the data.
 