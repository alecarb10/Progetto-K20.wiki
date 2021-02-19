Configurazione Database
Scaricare MySQL https://dev.mysql.com/downloads/mysql/ per il proprio SO.

Avviare il server MySQL (es. Start -> digitare services -> avviare MySQL80) ;

Tramite WorkBench creare una nuova connessione ‘Tournament’ con:

o Hostname: 127.0.0.1 oppure localhost (default)

o Port: 3306 (default)

o Username: root

o Password: admin

E’ necessario impostare la password admin direttamente per il server MySQL, per farlo lanciare uno script sql con il seguente comando: 
ALTER USER 'root'@'localhost' IDENTIFIED BY 'admin'.

Altra soluzione: modificare i parametri username e password all’interno della classe DBConnection.java (src/services/persistence/util) con i 
propri.
Eseguire lo script “tournamentDB.sql” (src/services/persistence) per creare il db e le sue tabelle;

Eseguire lo script “scriptingTest.sql” (src/services/persistence) per riempire le tabelle al fine di testare direttamente il funzionamento del progetto.

Configurazione JavaFX
Scaricare javafx SDK (versione 11.0.2) https://gluonhq.com/products/javafx/ per il proprio SO;

Estrarre il contenuto della cartella compressa direttamente in C: , in modo da avere una cartella denominata “javafx-SDK-11.0.2” ;

Aprire Eclipse -> Help -> Eclipse Marketplace -> scaricare e installare “e(fx)clipse” ;

Su Eclipse -> Preferences -> JavaFX -> impostare il path della cartella estratta ;

Per mandare in esecuzione l’interfaccia grafica -> selezionare la classe -> tasto destro sulla classe -> Run as -> Run Configurations… -> Arguments -> VMArguments e copiare la stringa:

--module-path "C:\javafx-sdk-11.0.2\lib" --add-modules javafx.controls,javafx.fxml
NOTA: questo punto va ripetuto solo la prima volta per ogni GUI.