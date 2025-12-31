# TP 12 – Service SOAP avec Apache CXF (JAX-WS, JAXB, WSDL, WS-Security)
# Par: Rim EL ABBASSI
## Cours
**Architecture Microservices : Conception, Déploiement et Orchestration**

---

## 📌 Aperçu

Ce TP a pour objectif de concevoir et déployer un **service SOAP en Java** en utilisant **Apache CXF**.  
L’approche suivie est **code-first**, permettant de générer automatiquement le **WSDL**, de tester le service via **SoapUI**, de consommer l’API avec un **client Java**, puis d’ajouter une première couche de **sécurité WS-Security (UsernameToken)**.

Le flux pédagogique est le suivant :

> **Code Java → WSDL → Test → Client → Sécurité**

---

## 🎯 Objectifs pédagogiques

À la fin de ce TP, vous serez capable de :

- Structurer un service SOAP avec **JAX-WS** et **Apache CXF**
- Comprendre la structure d’un **WSDL** (types, messages, portType, binding, service)
- Sérialiser des objets Java en XML avec **JAXB**
- Tester un service SOAP avec **SoapUI**
- Consommer un service SOAP via un **client Java**
- Mettre en place une authentification **WS-Security (UsernameToken)**

---

## 🧰 Panorama des outils

| Outil | Rôle |
|------|------|
| **Apache CXF** | Framework SOAP/REST, publication d’endpoint, WSDL, WS-Security |
| **JAX-WS** | Standard Java pour services SOAP |
| **JAXB** | Sérialisation XML ↔ POJO |
| **WSDL** | Contrat XML du service |
| **WS-Security (WSS4J)** | Sécurité au niveau message SOAP |
| **SoapUI** | Test graphique des services SOAP |
| **UDDI** | Registre SOA (culturel, peu utilisé aujourd’hui) |

---

## 🔄 Architecture et flux d’appel

1. Le client récupère le **WSDL**
2. CXF reçoit la requête SOAP via HTTP/HTTPS
3. Les intercepteurs **WS-Security IN** valident l’authentification
4. JAX-WS route la requête vers la bonne opération
5. JAXB désérialise XML → POJO
6. La logique métier est exécutée
7. JAXB sérialise POJO → XML
8. Les intercepteurs **WS-Security OUT** sécurisent la réponse
9. La réponse SOAP est renvoyée au client

---
<img width="1286" height="556" alt="image" src="https://github.com/user-attachments/assets/bf98df95-8f67-4d50-970d-eb438bf3c66f" />
<img width="1200" height="607" alt="image" src="https://github.com/user-attachments/assets/a52a53fc-12da-4a87-a70a-a98d98ff5db6" />
<img width="1190" height="610" alt="image" src="https://github.com/user-attachments/assets/ad05ee0a-3bb6-4ab7-b770-498168164842" />
<img width="1275" height="624" alt="image" src="https://github.com/user-attachments/assets/730eaa38-d666-45f8-aad8-8c119246819b" />
<img width="1058" height="529" alt="image" src="https://github.com/user-attachments/assets/6717d91a-9e0d-4076-9d95-867dd894979a" />
<img width="1294" height="607" alt="image" src="https://github.com/user-attachments/assets/a3c01799-3d6c-4c1f-9b6f-0ada0b036242" />

