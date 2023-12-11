### Tabla resumen de convensión de nombres
Las siguientes reglas describen las pautas de nomenclatura para diferentes objetos:


| Object 						| Notation 			| Lenght| Prefix | Suffix   | Example| 
|:------------------------------|:------------------|:------|:-------|:---------|:--------------------------------------------------| 
| Database 						| Upper Snake Case 	| 30  	| No 	 | No 		| `EXAMPLE_DATABASE` 										 
| Schema 						| Camel Case 		| 30 	| No 	 | No 		| `contractManagement` 								 
| Table 						| Pascal Case 		| 128 	| No 	 | No 		| `MyTable` 										 
| Historical Table 				| Pascal Case 		| 128 	| No 	 | History 	| `MyTableHistory` 										 
| Log Table 					| Pascal Case 		| 128 	| No 	 | Log 		| `MyTableLog` 										 
| Column table 					| Pascal Case 		| 128 	| No 	 | No 		| `MyColumn` 	
| Temporal table 				| Pascal Case 		| 128 	| No 	 | _TT 		| `MyTable_TT`  
| Column default values 		| Pascal Snake Case | 128 	| DF_ 	 | No 		| `DF_Table_Column` 
| Table primary key 			| Pascal Snake Case | 128 	| PK_ 	 | No 		| `PK_Table_Columns`  
| Table Unique key 				| Pascal Snake Case | 128 	| AK_ 	 | No 		| `AK_Table_Column`  
| Table foreign key 			| Pascal Snake Case | 128 	| FK_ 	 | No 		| `FK_Table_TableReferences_Column` 
| Trigger 						| Pascal Snake Case | 128 	| tr_ 	 | No 		| `tr_Table_LogicalName` 
| View 							| Pascal Case 		| 128 	| vi_ 	 | No 		| `vi_LogicalName` 
| Stored procedure 				| Pascal Case 		| 128 	| usp_   | No 		| `usp_LogicalName`  
| Scalar user-defined function 	| Pascal Case 		| 128 	| udf_   | No 		| `udf_LogicalName`
| Table-Value function 			| Pascal Case 		| 128 	| tvf_   | No 		| `tvf_LogicalName` 
| Synonym 						| Pascal Case 		| 128 	| syn_   | No 		| `syn_LogicalName`  
| Linked server 				| Upper Snake Case 	| 128 	| LS_    | No 		| `LS_LOCATION_SERVER`  

#### Reglas generales:
- Para los casos donde necesite utilizar tablas de historial pero cuente con una versión igual o mayor a SQL Server 2016 deberá optar por utilizar tablas [temporales versionadas por el sistema](https://docs.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables?view=sql-server-ver16).