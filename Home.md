Welcome to the KDM-ICP-7. wiki!     
In this assignment we learned about Protege,Ontologies.     
Protege is a free, open-source platform to construct domain models and knowledge-based applications with ontologies.      
Ontologies range from taxonomies, classifications, database schemas to fully axiomatized theories.     
We had created a new ontology file and in the entities tab then to clases tab we had created subclasess Student,Gender,Library.     
Similarly we had created sub clasess for Student as KDM,ICP,DAA and for Library as KDM_Textbook,ICP_Textbook,DAA_Textbook.      
Now in individuals tab select Gender and add individuals as male,female.      
Later  object properties add sub properties as hasGender,hasenrolled.Add student as domain and gender as range.     
Create new sub property FullName and set domain as student and xsd:string as range.      
Select hasGender as restricted property and  Gender as restriction and Select Exactly(exact cardinality) as Restriction Type and Select 1 as Cardinality.    
We will get an Ontology output as shown in the image below;       
![](https://github.com/SAICHANDUALURI/KDM-ICP-7/blob/main/DOCUMENTS/KDM7.JPG)        
we have statistics:-        
   Classes: 9       
   Object prop: 3        
   Datatype prop: 1       
   Individuals: 2        
   Nodes: 11          
   Edges: 10        
a) Entities: Student,Course,Library,Gender,KDM,ISL,DAA,KDM_Textbook,ISL_Textbook,DAA_Textbook.       
b) Predicates: hasGender,hasTextbook,hasenrolled.         
c) Triplets: Student-hasGender-Gender,Student-hasEnrolled-KDM,Student-hasEnrolled-ISL,Student-hasEnrolled-DAA,Library-hasTextbook-KDMtextbook,Library=hasTextbook-ISLtextbook,Library-hasTextbook-DAAtextbook.         




