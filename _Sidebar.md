Il codice che hai fornito utilizza elementi `<details>` e `<summary>` HTML per creare un menu espandibile.  Per mantenere il menu aperto fino a quando non viene chiuso esplicitamente con un altro clic, devi utilizzare JavaScript.  Non è possibile ottenere questo comportamento solo con HTML.

Ecco il codice modificato con l'aggiunta di JavaScript:

```html
<details id="myDetails">
  <summary><img src="https://github.com/user-attachments/assets/a5043471-cf65-4650-80e6-7f4afb343923" height="32">Italiano</summary>

  ## [Introduzione](./Introduzione:-0.-Index)
  ## [Aiuto ai principianti](./Principianti:-0.-Index)
  1. [Questioni di sicurezza](./Principianti:-1.-Questioni-di-sicurezza) - **Non saltare questo passaggio**
  2. [Preparazione dell'hardware del K40 e non solo](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo)
  3. [Installazione Meerk40t](./Principianti:-3.-Installazione-Meerk40t)
  4. [Nozioni base sulle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser)
  5. [Descrizione dell'interfaccia utente](./Principianti:-5.-Descrizione-dellinterfaccia-utente)

</details>

<script>
  document.addEventListener('DOMContentLoaded', function() {
    const detailsElement = document.getElementById('myDetails');
    // Apre il menu all'avvio
    detailsElement.open = true;
  });
</script>
```

**Spiegazione delle modifiche:**

* **`id="myDetails"`:**  È stato aggiunto un attributo `id` all'elemento `<details>`. Questo ID è necessario per poter selezionare l'elemento con JavaScript.  Assicurati che questo ID sia unico nella tua pagina.

* **`<script>` tag:**  È stato aggiunto un blocco `<script>` contenente codice JavaScript. Questo codice viene eseguito dopo che il DOM (Document Object Model) è stato completamente caricato.

* **`document.addEventListener('DOMContentLoaded', ...)`:** Questo assicura che lo script venga eseguito solo dopo che la pagina è stata completamente caricata e il codice può accedere all'elemento `details`.

* **`detailsElement.open = true;`:** Questa riga imposta la proprietà `open` dell'elemento `<details>` a `true`, aprendolo.



# [Other languages](./)

<details><summary><img src="https://github.com/user-attachments/assets/a5043471-cf65-4650-80e6-7f4afb343923" height="32">Italiano</summary>

## [Introduzione](./Introduzione:-0.-Index)
## [Aiuto ai principianti](./Principianti:-0.-Index)
1. [Questioni di sicurezza](./Principianti:-1.-Questioni-di-sicurezza) - **Non saltare questo passaggio**
2. [Preparazione dell'hardware del K40 e non solo](./Principianti:-2.-Preparazione-Hw-K40-e-non-solo)
3. [Installazione Meerk40t](./Principianti:-3.-Installazione-Meerk40t)
4. [Nozioni base sulle lavorazioni laser](./Principianti:-4.-Nozioni-base-sulle-lavorazioni-laser)
5. [Descrizione dell'interfaccia utente](./Principianti:-5.-Descrizione-dellinterfaccia-utente)

</details>

---
# [Introduction](./)
## [Beginners Help](./Beginners:-0.-Index)
1. [**Safety matters**](./Beginners:-1.-Safety-matters) - **Do not skip this**
2. [Preparing your K40 hardware](./Beginners:-2.-Preparing-your-K40-hardware)
3. [Installing MeerK40t](./Beginners:-3.-Installing-MeerK40t)
4. [Laser Burning Basics](./Beginners:-4.-Laser-Burning-Basics)
5. [Understanding the User Interface](./Beginners:-5.-Understanding-the-User-Interface)
6. [Loading a file to burn](./Beginners:-6.-Loading-a-file-to-burn)
7. [Setting burn operations](./Beginners:-6.-Setting-burn-operations)
8. [Aligning your material](./Beginners:-7.-Aligning-your-material)
9. [Executing a burn](./Beginners:-8.-Executing-a-burn)
10. [Getting more help](./Beginners:-9.-Getting-more-help)
## [Detailed Manual (v0.7.0)](./Doc:-0.-Index)
A definitive manual on using Meerk40t. (To be written)
1. [The User Interface](./Doc:-1.-User-Interface)
2. [Configuring Meerk40t](./Doc:-2.-Configuring-Meerk40t)
3. [Opening and Saving files](./Doc:-3.-Opening-and-Saving-Files)
4. [Operations and their Settings](./Doc:-4.-Operations-and-their-settings)
5. [Raster Wizards and Scripts](./Doc:-5.-Raster-wizards-and-scripts)
6. [Navigation](./Doc:-6.-Navigation)
7. [Executing a burn](./Doc:-7.-Executing-a-burn)
8. [Console Terminal](./Doc:-8.-Console-Terminal)
9. [Element-Generation](./Doc:-9.Element-Generation-and-Manipulation)
10. [Command Line options](./Doc:-10.-Command-Line)

## Ad-hoc help
Definitive guides to general laser activities.
(To be written)
* [Air assist](./Help:-Air-assist)
* [Definitive Guide to Alignment](./Help:-Alignment)
* [Laser power control - PWM/PPI](./Help:-Laser-power-control)
* [Materials](./Help:-Materials)
* [Mirrors & Lenses](./Help:-Mirrors-Lenses)

## Installation Guides
How to install Meerk40t
* [Source](./Install:-Source)
* [Linux: Mint](./Install:-Linux-Mint)
* [Linux: Raspberry Pi](./Install:-Raspberry-Pi)
* [Linux: Ubuntu](./Install:-Ubuntu-Linux)
* [Linux: Ubuntu 18.04.03](./Install:-Ubuntu-18.04.3)
* [Linux: Debian 8 Jessie](./Install:-Linux-Debian)
* [Mac OS](./Install:-Mac-OS)
* [Windows](./Install:-Windows)

## [0.8 Release Info](./V0.8-Intro)
Incomplete Documentation about the new release of meerk40t with some insights about the new functionalities
* [Laser-Features](./V0.8-Laser-Features)
* [The new GUI](./V0.8-New-GUI)
* [New GUI-Features](./V0.8-New-Features)

## Proffer aid
We would welcome your help to deliver an even better experience.
* [So you want to contribute](./Proffer:-Help-wanted)
* [Helping with the Wiki](./Proffer:-Creating-a-wiki-page)
* [Foreign language translations](./Proffer:-Foreign-language-translations)
* [Your development environment](./Proffer:-Development-environment)

## Technical information
How some Meerk40t internals work for developers.
* [Channels](./Tech:-Channels)
* [Choices](./Tech:-Choices)
* [Contexts](./Tech:-Contexts)
* [Generating executables](./Tech:-Generating-executables)
* [Internal laser commands](./Tech:-Internal-laser-commands)
* [Kernel APIs](./Tech:-Kernel-APIs)
* [Lhymicro control protocols](./Tech:-Lhymicro-control-protocols)
* [Lhymicro M2-Nano hardware](./Tech:-Lhymicro-M2-Nano-hardware)
* [Lhymicro M2 Nano speeds](./Tech:-Lhymicro-M2-Nano-speeds)
* [Lifecycle](./Tech:-Lifecycle)
* [Meerk40t specific API](./Tech:-Meerk40t-specific-API)
* [Modifiers](./Tech:-Modifiers)
* [Modules](./Tech:-Modules)
* [Newlydraw Commands](./Tech:-Newlydraw-Commands)
* [Persistent settings](./Tech:-Persistent-settings)
* [Plugins](./Tech:-Plugins)
* [Plugin API examples](./Tech:-Plugin-API-examples)
* [Registered objects](./Tech:-Registered-objects)
* [Scheduler](./Tech:-Scheduler)
* [Shutdown](./Tech:-Shutdown)
* [Signals](./Tech:-Signals)
* [SVG namespace](./Namespace)
* [Threading](./Tech:-Threading)
* [UI Design Guide](./Tech:-UI-Design-Guide)
* [Updater FAQs](./Tech:-Updater-FAQs)
* [Zingl-Bresenham curve plotting](./Tech:-Zingl-Bresenham-Curve-Plotting)

###### [Wiki change log](./_history)