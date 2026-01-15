# gitHub_Bistrik_Vavra_Vjezba1
Upoznavanje sa osnovama gita
Pitanja za ponavljanje
# Pitanja i Odgovori – VS Code

## 1. Što je Visual Studio Code i za što se najčešće koristi?
Visual Studio Code (VS Code) je besplatni editor koda koji se koristi za pisanje, uređivanje i debugiranje koda u raznim programskim jezicima.

## 2. Kako se zove panel u kojem vidiš sve datoteke i mape svog projekta?
*Explorer*.

## 3. Kako možeš instalirati ekstenzije u VS Codeu i čemu one služe?
Ekstenzije se instaliraju preko **Extensions** panela.  
One dodaju funkcionalnosti poput podrške za jezike, formatiranja koda, tema i alata.

## 4. Kako otvoriti postojeći projekt ili mapu u VS Code-u?
*File → Open Folder* i odabereš mapu projekta.

## 5. Što se sve može raditi u Exploreru?
* pregled datoteka i mapa  
* stvaranje novih datoteka  
* brisanje, preimenovanje i premještanje  
* otvaranje datoteka u editoru  

## 6. Kako možeš brzo pronaći određenu datoteku u projektu?
**Ctrl + P** i upišeš ime datoteke.

## 7. Kako možeš istovremeno gledati dvije različite datoteke u editoru?
*Split Editor* ili povuci karticu datoteke u stranu.

## 8. Kako pokrećeš automatsko formatiranje koda u VS Code-u?
**Shift + Alt + F** ili desni klik → *Format Document*.

## 9. Što je version control i zašto se koristi?
Version control (Git) prati promjene u projektu i omogućava vraćanje starijih verzija te rad u timu.

## 10. Kako se u VS Code-u otvara panel za Git (Source Control)?
Klikom na ikonu **Source Control** (simbol grananja).

## 11. Što znače commit, push, pull?
* **Commit** – spremanje promjena lokalno  
* **Push** – slanje promjena na GitHub  
* **Pull** – preuzimanje novijih promjena s GitHuba  

## 12. Čemu služi commit poruka i kako treba izgledati?
Objašnjava što je promijenjeno.  
Treba biti kratka i jasna, npr.:  
„Popravljen bug u login funkciji.”

## 13. Kako možeš vidjeti koje si promjene napravio u pojedinoj datoteci?
Klikom na datoteku u **Source Control** panelu – prikazuje se *diff*.

## 14. Kreiraš novu datoteku. Koji su koraci da se promjena pošalje na GitHub?
1. Promjena se pojavi u Source Control.  
2. Klikneš **Stage Changes (+)**.  
3. Napišeš commit poruku.  
4. Klikneš **Commit**.  
5. Klikneš **Push**.

## 15. Kako se vraćaš na stariju verziju datoteke ako si pogriješio?
Otvaranjem povijesti (History) i vraćanjem datoteke ili projekta na stariji commit.

## 16. Na koji način možeš provjeriti status projekta i koje datoteke su izmijenjene?
U **Source Control** panelu vidiš sve izmijenjene datoteke i njihove statuse (modified, added, deleted).

Unity direktoriji
Assets

Direktorij Assets sadrži sve resurse projekta kao što su skripte, modeli, teksture, materijali, scene i audio datoteke.
Ovo je glavni direktorij u kojem se razvija sadržaj igre i mora biti uključen u Git repozitorij.

Library

Direktorij Library sadrži privremene i generirane datoteke koje Unity automatski stvara za brže učitavanje projekta.
Ovaj direktorij se ne sprema u Git, jer se može ponovno generirati pri otvaranju projekta.

Logs

Direktorij Logs sadrži zapise (logove) koje Unity koristi za dijagnostiku i praćenje rada aplikacije.
Ove datoteke nisu potrebne za dijeljenje projekta i ignoriraju se putem .gitignore.

Packages

Direktorij Packages sadrži informacije o Unity paketima i njihovim verzijama koje projekt koristi.
Ovaj direktorij je važan za ispravan rad projekta i uključuje se u Git repozitorij.

ProjectSettings

Direktorij ProjectSettings sadrži konfiguraciju projekta, uključujući grafičke postavke, input, build opcije i ostale postavke.
Potrebno ga je verzionirati kako bi svi članovi tima imali iste postavke projekta.

UserSettings

Direktorij UserSettings sadrži postavke specifične za pojedinog korisnika i računalo.
Ovaj direktorij se ne dodaje u Git, jer se razlikuje od korisnika do korisnika.

.vscode

Direktorij .vscode sadrži postavke Visual Studio Code editora (npr. preporučena proširenja).
Ovisno o projektu, može se ignorirati ili uključiti, ali najčešće se ne verzionira.

.gitignore datoteka

Datoteka .gitignore služi za definiranje koje datoteke i direktoriji se ne smiju dodati u Git repozitorij.

U ovom projektu .gitignore sprječava dodavanje:

direktorija Library

direktorija Logs

direktorija UserSettings

privremenih i automatski generiranih datoteka

build i cache datoteka

Time se repozitorij održava čistim, manjim i preglednijim, a izbjegavaju se nepotrebne datoteke koje se mogu ponovno generirati.