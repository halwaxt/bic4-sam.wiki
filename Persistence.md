# Tabellen
1) Client Kunden bzw. Mitarbeiterinformationen zu speichern:  
User-ID (INT_10) - Schlüsselfeld    
Nachname (CHAR)	  
Vorname (CHAR)	  
Mitarbeiter (CHAR_1)	  
Volumen (Double)  

				
2) Depot			
Kunde (INT_10) - Schlüsselfeld/Fremdschlüssel  
Company Name (STRING) - Schlüsselfeld  
Timestamp (INT) - Schlüsselfeld  
Shares (INT)  
Trade Price (Double)  

3) Stock-Persistenz?
				
## Tabelle Client				
Bei Anlage wird automatisch eine User-ID vergeben, Nachname, Vorname und Volumen sind Pflichtfelder. Ist der Client
auch ein Mitarbeiter wird diese Flag gesetzt.

## Tabelle Depot
Bei jeder Transaktion werden alle Informationen dazu gespeichert, An- und Verkauf unterscheiden sich dabei durch das Vorzeichen der Shares.		
				
# Datenbankoperationen
User-ID	createClient(char nachname, char vorname, char mitarbeiter, double volumen)  
legt einen Kunden an			
				
List<Client> getClients(int User-ID, char nachname, char vorname)  
liefert Informationen zu Kunden, alle Übergabeparameter sind mit Wildcard möglich


