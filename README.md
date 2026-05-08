# LoadMaster

# Kemp LoadMaster: Upgrade van Standard naar Enterprise Subscriptie

Dit document beschrijft de stappen die een klant moet doorlopen om een bestaande
**Standard**-subscriptie om te zetten naar een **Enterprise**-subscriptie.

---

## Wat verandert er?

| Kenmerk | Standard | Enterprise |
|---|---|---|
| Support uren | 5×10 (werkdagen) | 24×7 |
| Software updates | ✅ | ✅ |
| Beveiligingsupdates | ✅ | ✅ |
| WAF (Web Application Firewall) | ❌ | ✅ |
| GSLB (Global Server Load Balancing) | ❌ | ✅ |
| Geavanceerde authenticatie | ❌ | ✅ |
| Extra beveiligingsfuncties | ❌ | ✅ |

---

## Stap 1 – Neem contact op met Kemp Sales

Subscriptie-upgrades verlopen via het Kemp verkoopteam.

- **E-mail:** sales@kemptechnologies.com
- **Telefoon:** +1-844-697-8010
- **Webformulier:** https://kemptechnologies.com/contact

Vermeld in uw bericht:
- Bedrijfsnaam en contactgegevens
- Serienummer van uw LoadMaster(s)
- Huidig niveau: Standard → gewenst: Enterprise

> 💡 Serienummer terugvinden via:
> `System Configuration > System Administration > System Information`

---

## Stap 2 – Kemp verwerkt de nieuwe licentie

Na aankoop verwerkt Kemp de Enterprise-licentie in uw account.
U past deze vervolgens zelf toe via de webinterface.

---

## Stap 3 – Licentie bijwerken op de LoadMaster

### Methode A – Online

1. Open de **LoadMaster webinterface**
2. Ga naar: `System Configuration > System Administration > Update License`
3. Kies **Online**
4. Voer uw **KEMP ID** en **wachtwoord** in
5. Klik op **Update License**

### Methode B – Offline

1. Ga naar: `System Configuration > System Administration > Update License`
2. Kies **Offline** en klik op **Get License**
3. Voer uw **KEMP ID** en **wachtwoord** in *(Order ID leeg laten)*
4. U ontvangt de licentie per e-mail
5. Plak de licentietekst in het veld **License**
6. Klik op **Update License**

---

## Stap 4 – Verificatie

1. Ga naar: `System Configuration > System Administration > System Information`
2. Controleer of het niveau nu **Enterprise** toont
3. Controleer of **WAF** en **GSLB** beschikbaar zijn in het menu

---

## HA-configuratie (meerdere nodes)?

Herhaal stap 3 voor elke node. Begin met de **standby** node,
dan de **actieve** node om serviceonderbreking te minimaliseren.

---

## Nuttige links

- [Subscriptie-overzicht](https://kemptechnologies.com/subscription/loadmaster-licensing)
- [Functievergelijking](https://kemptechnologies.com/pricing/features)
- [Licentie bijwerken (FAQ)](https://kemptechnologies.com/faq/licensing/how-update-license-loadmaster)
- [Support Community](https://community.progress.com/s/products/loadmaster)

---
*Laatste update: mei 2026*
