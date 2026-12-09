#### Definició del sistema

El sistema informàtic de La FUSTA té tres parts: els components, com es relacionen entre ells i les persones que el fan servir. L'expliquem de manera general, sense entrar en detalls.

##### Composició

Aquests són els components principals:

**Maquinari (els aparells)**

- **Servidor:** l'ordinador central, on funcionen els programes.
- **Ordinadors d'oficina:** els que fan servir la direcció i el personal d'oficina.
- **Ordinadors del taller:** els que fan servir els treballadors del taller.
- **Switchos:** connecten els equips a la xarxa.
- **Tallafocs:** protegeix la xarxa dels atacs d'Internet.

**Programari (els programes)**

- **Programa de gestió (ERP):** porta els clients, els projectes, la comptabilitat, els treballadors i les incidències.
- **Base de dades:** guarda les dades de l'empresa.
- **Programa de tall de fusta:** planifica el tall per aprofitar millor el material.
- **Web de l'empresa:** perquè els clients ens coneguin i ens contactin.
- **Programa de còpies de seguretat:** copia les dades perquè no es perdin.

##### Estructura

**Xarxa (VLANs)**

El router té tres VLANs. Cadascuna es fa servir per a una zona de l'empresa:

- **VLAN 10 – Oficina**
  - S'utilitza a: l'oficina.
  - Qui hi és: direcció, administració i personal d'oficina.
  - Equips: ordinadors d'oficina.
  - Accedeixen a: l'ERP i els fitxers (VLAN 30).
- **VLAN 20 – Taller**
  - S'utilitza a: el taller.
  - Qui hi és: treballadors del taller.
  - Equips: ordinadors del taller, amb el programa de tall.
  - Accedeix a: l'ERP (VLAN 30).
- **VLAN 30 – Servidors**
  - S'utilitza a: la sala de comunicacions.
  - Equips: servidor de gestió (Odoo), servidor de fitxers (Nextcloud) i servidor de còpies.
  - Només hi accedeixen les altres VLANs, i només als serveis que necessiten.

El router decideix quines VLANs poden parlar entre elles. La VLAN 10 i la VLAN 20 arriben a la VLAN 30, però no entre elles.

**Programes (qui fa servir què)**

- **Ordinadors d'oficina → ERP:** porten clients, projectes i comptabilitat.
- **Ordinadors d'oficina → Fitxers:** guarden i obren documents.

- **Ordinadors del taller → ERP:** consulten les feines i avisen d'incidències.
- **Programa de tall ↔ ERP:** l'ERP envia les feines i el programa de tall torna el material gastat.

- **Web de l'empresa → ERP:** les peticions dels clients arriben a l'ERP.
- **Còpies → ERP i fitxers:** copia les seves dades.

##### Entorn

**Actors (les persones)**

- **Direcció i administració** (VLAN 10)
  - Volen: portar la comptabilitat i controlar l'empresa.
  - Fan servir: ordinadors d'oficina, ERP i fitxers.
- **Personal d'oficina** (VLAN 10)
  - Volen: portar clients, projectes i pressupostos.
  - Fan servir: ordinadors d'oficina, ERP i fitxers.
- **Treballadors del taller** (VLAN 20)
  - Volen: consultar feines, fer el tall i avisar d'incidències.
  - Fan servir: ordinadors del taller, ERP i programa de tall.
- **Clients**
  - Volen: conèixer l'empresa i demanar informació.
  - Fan servir: la web de l'empresa.


##### Diagrames
- **Diagrama 1:** els components, els programes del servidor i els actors.
   ![Diagrama 1](diagrama_components_fusta_servidors.png)  
  
- **Diagrama 2:** la xarxa i el suport (switchos, tallafocs, SAI i antivirus).
   ![Diagrama 2](diagrama_xarxa_fusta_vlan_numerades.png) 
