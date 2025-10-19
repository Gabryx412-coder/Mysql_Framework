# **Mysql_Framework**

[![RSpec](https://github.com/Gabryx412-Coder/mysql_framework/actions/workflows/rspec.yml/badge.svg)](https://github.com/Gabryx412-Coder/mysql_framework/actions/workflows/rspec.yml)  
[![Maintainability](https://api.codeclimate.com/v1/badges/36068a1f03ea88d08b86/maintainability)](https://codeclimate.com/github/Gabryx412-Coder/mysql_framework/maintainability)  
[![Test Coverage](https://api.codeclimate.com/v1/badges/36068a1f03ea88d08b86/test_coverage)](https://codeclimate.com/github/Gabryx412-Coder/mysql_framework/test_coverage)  
[![Gem Version](https://badge.fury.io/rb/mysql_framework.svg)](https://badge.fury.io/rb/mysql_framework)

Benvenuto in **Mysql_Framework**, un framework leggero progettato per semplificare le interazioni con **MySQL**, fornendo **manager e strumenti integrati** per gestire connessioni, query e migrazioni in modo efficiente.

---

## **Installazione**

Aggiungi la seguente riga al tuo **Gemfile** dell’applicazione:

```ruby
gem 'mysql_framework'
```

---

## **Utilizzo**

### **Variabili d’Ambiente**

#### **Connessione MySQL**

* `MYSQL_HOST` – Host del server MySQL  
* `MYSQL_PORT` – Porta del server MySQL  
* `MYSQL_DATABASE` – Nome del database  
* `MYSQL_USERNAME` – Nome utente per l’accesso  
* `MYSQL_PASSWORD` – Password per l’accesso  

#### **Timeout MySQL**

* `MYSQL_READ_TIMEOUT` – Tempo massimo prima del timeout in lettura dal DB (default: `30` secondi)  
* `MYSQL_WRITE_TIMEOUT` – Tempo massimo prima del timeout in scrittura sul DB (default: `10` secondi)  

#### **Pooling delle Connessioni**

* `MYSQL_START_POOL_SIZE` – Numero iniziale di connessioni create di default (default: `1`)  
* `MYSQL_MAX_POOL_SIZE` – Numero massimo di connessioni che il pool può gestire (default: `5`)  

#### **Migrazioni MySQL**

* `MYSQL_MIGRATION_TABLE` – Nome della tabella che tiene traccia delle migrazioni applicate (default: `migration_script_history`)  
* `MYSQL_MIGRATION_LOCK_TTL` – Durata del lock durante una migrazione (default: `2000 ms / 2 secondi`)  
* `MYSQL_MIGRATION_LOCK_MAX_ATTEMPTS` – Numero massimo di tentativi per ottenere il lock (default: `300`)  
* `MYSQL_MIGRATION_LOCK_RETRY_DELAY_S` – Attesa tra i tentativi di lock (default: `1` secondo)  
* `REDIS_URL` – URL del server Redis utilizzato per gestire i lock delle migrazioni  

#### **Altre Variabili**

* `MYSQL_PARTITIONS` – Numero di partizioni da creare per una tabella partizionata (default: `500`)  

---

## **Script di Migrazione**

Gli script di migrazione devono seguire questo formato:

```ruby
class CreateDemoTable < MysqlFramework::Scripts::Base
  def initialize
    @identifier = 201806021520 # 15:20 02/06/2018
  end

  def apply(client)
   client.query(<<~SQL)
      CREATE TABLE IF NOT EXISTS `#{table_name}` (
        `id` CHAR(36) NOT NULL,
        `name` VARCHAR(255) NULL,
        `created_at` DATETIME NOT NULL,
        `updated_at` DATETIME NOT NULL,
        PRIMARY KEY (`id`)
      )
    SQL
  end

  def rollback(client)
    client.query(<<~SQL)
      DROP TABLE IF EXISTS `#{table_name}`
    SQL
  end

  def tags
    [table_name]
  end

  private

  def table_name
    DemoTable::NAME
  end
end
```

---

### **#initialize**

Il metodo `initialize` deve impostare la variabile `@identifier`, che rappresenta un timestamp univoco per la migrazione:

```ruby
@identifier = 201806021520 # 15:20 02/06/2018
```

Assicurati che `@identifier` sia un **intero**, altrimenti `MysqlFramework::Scripts::Manager` potrebbe non riconoscere correttamente le migrazioni pendenti.

---

### **#apply**

Il metodo `apply` esegue la migrazione.  
All’interno è disponibile un’istanza di `Mysql2::Client` denominata `client`.

---

### **#rollback**

Il metodo `rollback` annulla la migrazione.  
Anche qui è disponibile `client` come istanza di `Mysql2::Client`.

---

### **#tags**

I **tag** servono per eseguire solo specifiche migrazioni (ad esempio nei test), evitando di applicare tutte le migrazioni.

---

### **Esecuzione delle Migrazioni**

Usa il metodo:

```ruby
MysqlFramework::Scripts::Manager#execute
```

per eseguire tutte le migrazioni pendenti.

---

## **MysqlFramework::Scripts::Table**

Serve per **registrare le tabelle** all’interno del framework, così che il gestore degli script possa sapere quali eliminare o aggiornare.

```ruby
class DemoTable
  extend MysqlFramework::Scripts::Table

  NAME = 'demo'

  register_table NAME
end
```

---

## **MysqlFramework::Connector**

Il **connettore** gestisce il **pooling delle connessioni MySQL2::Client**, fornendo metodi sicuri per eseguire query e transazioni.

```ruby
connector = MysqlFramework::Connector.new
connector.setup
connector.query(<<~SQL)
  SELECT * FROM gems
SQL
```

### **Opzioni Personalizzate**

Puoi sovrascrivere i valori di default:

```ruby
options = {
  host: ENV.fetch('MYSQL_HOST'),
  port: ENV.fetch('MYSQL_PORT'),
  database: ENV.fetch('MYSQL_DATABASE'),
  username: ENV.fetch('MYSQL_USERNAME'),
  password: ENV.fetch('MYSQL_PASSWORD'),
  reconnect: true
}
MysqlFramework::Connector.new(options)
```

---

### **#setup**

Inizializza il pool di connessioni creando `ENV['MYSQL_START_POOL_SIZE']` istanze di `Mysql2::Client`.  
Ideale quando si usano processi fork, poiché le connessioni vanno ricreate dopo il fork.

```ruby
connector.setup
```

---

### **#dispose**

Chiude tutte le connessioni e rimuove il pool.  
Perfetto come procedura di **cleanup** alla chiusura del processo.

```ruby
connector.dispose
```

---

### **#check_out / #check_in**

Estrae un client dal pool e lo restituisce dopo l’uso:

```ruby
client = connector.check_out
# ...
connector.check_in(client)
```

---

### **#with_client**

Estrae un client dal pool, lo passa a un blocco e lo reinserisce automaticamente:

```ruby
connector.with_client do |client|
  client.query('SELECT * FROM gems')
end
```

Può anche accettare un client esistente (utile nelle transazioni):

```ruby
connector.with_client(existing_client) do |client|
  client.query('SELECT * FROM gems')
end
```

---

### **#execute**

Esegue un’istruzione preparata con sostituzione dei valori:

```ruby
insert = MysqlFramework::SqlQuery.new.insert(gems)
  .into(gems[:id],gems[:name],gems[:author],gems[:created_at],gems[:updated_at])
  .values(SecureRandom.uuid,'mysql_framework','Gabryx412-Coder',Time.now,Time.now)

connector.execute(insert)
```

Può anche usare un client esistente:

```ruby
connector.execute(insert, existing_client)
```

---

### **#query**

Esegue query dirette, con o senza client esistente:

```ruby
connector.query('SELECT * FROM versions')
connector.query('SELECT * FROM versions', existing_client)
```

---

### **#transaction**

Esegue più query in un’unica transazione (con rollback automatico in caso di errore):

```ruby
connector.transaction do |client|
  client.query(insert)
end
```

---

### **#default_options**

Opzioni di connessione predefinite:

```ruby
{
  host: ENV.fetch('MYSQL_HOST'),
  port: ENV.fetch('MYSQL_PORT'),
  database: ENV.fetch('MYSQL_DATABASE'),
  username: ENV.fetch('MYSQL_USERNAME'),
  password: ENV.fetch('MYSQL_PASSWORD'),
  reconnect: true
}
```

---

## **Classi SQL del Framework**

### **MysqlFramework::SqlCondition**

Rappresenta una condizione SQL:

```ruby
SqlCondition.new(column: 'name', comparison: '=', value: 'mysql_framework')
```

---

### **MysqlFramework::SqlColumn**

Rappresenta una colonna di una tabella:

```ruby
SqlColumn.new(table: 'gems', column: 'name')
```

---

### **MysqlFramework::SqlQuery**

Rappresenta un’intera query SQL:

```ruby
gems = MysqlFramework::SqlTable.new('gems')
guid = SecureRandom.uuid
```

Esempi: **INSERT**, **UPDATE**, **DELETE**, **BULK INSERT**, **UPSERT**  
(tutti gli esempi originali sono mantenuti).

---

### **MysqlFramework::SqlTable**

Rappresenta una tabella MySQL:

```ruby
MysqlFramework::SqlTable.new('gems')
```

---

## **Configurazione dei Log**

Per impostazione predefinita, `MysqlFramework` registra su `STDOUT`.  
Puoi definire un logger personalizzato:

```ruby
MysqlFramework.logger = Logger.new('development.log')
```

---

## **Contribuire**

Bug report e **pull request** sono benvenuti su GitHub:  
👉 [https://github.com/Gabryx412-Coder/mysql_framework](https://github.com/Gabryx412-Coder/mysql_framework)

Questo progetto promuove un ambiente di collaborazione **sicuro, inclusivo e rispettoso**, in conformità con il [Contributor Covenant](http://contributor-covenant.org).

---

## **Testing (con Docker)**

È fornito un file `docker-compose.yml` per l’esecuzione dei test automatici.

### **Setup**
```bash
docker-compose up -d
docker-compose exec test-runner bash
# Una volta nella shell del container:
bundle
```

### **Esecuzione Test**
```bash
bundle exec rspec
```

### **Pulizia**
```bash
docker-compose down
```

---

## **Licenza**

Questa gem è open source, rilasciata sotto licenza **[MIT](LICENSE)**.  
© 2025 **Gabryx412-Coder** – Tutti i diritti riservati.
