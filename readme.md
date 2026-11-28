# TP7 : Système distribué asynchrone JMS avec ActiveMQ

**Faculté des Sciences de Sfax** : Département d'informatique et des Communications
**Matière** : Développement d'applications réparties
**Auditoire** : LSI 3 : Année universitaire 2026 - 2027
**Réalisé par** : Islem Henteti
**Enseignante des TPs** : Zeineb Daoud

---

## 1. Objectif

Mettre en œuvre une communication client/serveur asynchrone avec **JMS** (Java Message Service) et le broker **Apache ActiveMQ**, selon le modèle **publish/subscribe** (Topic) :

- démarrage d'un broker ActiveMQ embarqué dans une application Java,
- un producteur (`JMSProducer`) qui publie un message sur un Topic,
- un consommateur (`JMSConsumer`) qui reçoit le message de façon asynchrone grâce à un `MessageListener`.

## 2. Environnement

| Outil | Version |
|---|---|
| JDK | 11 |
| IDE | IntelliJ IDEA |
| Gestionnaire de build | Maven |
| ActiveMQ | 5.19.1 |
| Versionnage | Git / GitHub |

## 3. Structure du projet

```
JMS/
├── pom.xml
├── README.md
├── images/
└── src/main/java/tn/fss/
    ├── EmbededActiveMQ.java
    ├── JMSConsumer.java
    └── JMSProducer.java
```

## 4. Configuration Maven

ActiveMQ 5.19.1 nécessite Java 11 minimum (`maven.compiler.source` et `maven.compiler.target` à 11).

## 5. Implémentation

### 5.1 Configuration Maven : `pom.xml`

![pom.xml](images/1.png)

Ajout des dépendances `activemq-client`, `activemq-broker` et `slf4j-simple`.

### 5.2 Le broker : `EmbededActiveMQ`

![EmbededActiveMQ](images/2.png)

Cette classe démarre le broker ActiveMQ directement depuis Java :

1. création d'un objet `BrokerService`,
2. ajout d'un connecteur TCP écoutant sur toutes les interfaces (`0.0.0.0`) au port **61616**,
3. démarrage du broker avec `start()`.

### 5.3 Le producteur : `JMSProducer`

![JMSProducer](images/3.png)

1. création d'une `ActiveMQConnectionFactory` avec l'URL `tcp://localhost:61616`,
2. création et démarrage de la `Connection`,
3. création d'une `Session` **transactionnelle** avec `AUTO_ACKNOWLEDGE`,
4. création du `Topic` `TP7.TOPIC`,
5. création d'un `MessageProducer` en mode **non persistant** (`DeliveryMode.NON_PERSISTENT`),
6. création et envoi du `TextMessage` *"Hello World! From: Islem Henteti"*,
7. `session.commit()` (obligatoire car la session est transactionnelle),
8. fermeture de la session et de la connexion.

### 5.4 Le consommateur : `JMSConsumer`

![JMSConsumer](images/4.png)

1. création de la `ConnectionFactory` avec l'URL `tcp://localhost:61616`,
2. création de la `Connection` et de la `Session`,
3. création du `Topic` `TP7.TOPIC` (même nom que le producteur),
4. création d'un `MessageConsumer`,
5. mise en place d'un **`MessageListener`** pour la réception asynchrone,
6. démarrage de la connexion avec `connection.start()`.

## 6. Exécution

Ordre de lancement :

1. `EmbededActiveMQ` (le broker doit rester actif),
2. `JMSConsumer` (lancé **avant** le producteur, car un Topic non durable ne conserve pas les messages),
3. `JMSProducer`.

### 6.1 Démarrage du broker

![Démarrage du broker](images/5.png)

Le broker ActiveMQ 5.19.1 démarre et écoute sur le port 61616. Les lignes rouges dans la console sont de simples logs `INFO` de SLF4J, pas des erreurs.

### 6.2 Consommateur en attente et envoi du message

![Consumer et Producer](images/6.png)

Le consommateur est connecté au Topic `TP7.TOPIC` et attend les messages. Le producteur publie ensuite le message puis ferme sa session et sa connexion.

### 6.3 Réception du message

![Message reçu](images/7.png)

Le consommateur reçoit le message de manière asynchrone via son `MessageListener`.

## 7. Synthèse

Ce TP m'a permis de mettre en pratique la communication **asynchrone** entre applications distribuées avec JMS.

- Le **broker ActiveMQ** joue le rôle d'intermédiaire : le producteur et le consommateur ne se connaissent pas et communiquent uniquement à travers lui. Cela assure un **découplage** entre les deux applications.
- Le modèle **publish/subscribe** (Topic) permet de diffuser un message à tous les consommateurs abonnés. Un Topic non durable ne conserve pas les messages : le consommateur doit donc être démarré avant le producteur.
- Le `MessageListener` permet une **réception asynchrone** : le consommateur n'est pas bloqué en attente, il traite le message dès son arrivée.
- La session du producteur étant **transactionnelle**, l'envoi n'est effectif qu'après `session.commit()`.
- Maven simplifie la gestion des dépendances (`activemq-client`, `activemq-broker`). J'ai aussi rencontré une erreur de version (`class file has wrong version 55.0, should be 52.0`), résolue en passant le projet en Java 11.

