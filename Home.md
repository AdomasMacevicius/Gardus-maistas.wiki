# 1. Sprendžiamo uždavinio aprašymas
<div align="justify"> Šiame skyriuje pateikiama kuriamos sistemos paskirtis ir aktualumas, bei apibrėžti funkciniai reikalavimai, kurie bus realizuoti projekto įgyvendinimo metu. </div>

## 1.1. Sistemos paskirtis
<div align="justify"> Šio projekto tikslas – sukurti informacinę platformą, kurioje platformos lankytojai galės greitai ir vienoje vietoje sužinoti apie kavinių teikiamą aktualią informaciją, jų paruoštą meniu, taip padedant naudotojui lengviau apsispręsti. </div>
<br>
<div align="justify"> Veikimo principas – kuriamą sistemą sudaro dvi dalys: internetinė taikomoji programa, kurią naudos lankytojai (svečiai), registruoti naudotojai (nariai), kavinių informacijos talpintojas (administratorius), ir taikomųjų programų programavimo sąsaja (angl. trump. „API“). </div>
<br>
<div align="justify"> Lankytojas, norėdamas naudotis šia platforma, turi apsilankyti internetiniame puslapyje. Esant platformoje, jis galės peržiūrėti patalpintų kavinių sąrašą, paspausti ant konkrečios kavinės ir pamatyti kavinės informaciją bei jos meniu. Taip pat lankytojas galės užsiregistruoti ir prisijungti prie platformos. Registruotas naudotojas papildomai galės palikti atsiliepimą (komentarą) konkrečios kavinės puslapyje. Kavinių informacijos talpintojas galės pateikti su kavinėmis susijusią informaciją, sudaryti kavinių meniu ir parengti menių patiekalų sąrašą. Be to, talpintojas galės pašalinti jau nebeaktualias kavines, meniu ar patiekalus. </div>

## 1.2. Funkciniai reikalavimai
Svečias galės:
1. Peržiūrėti patalpintas kavines;
2. Peržiūrėti konkrečią kavinę:
   - Pamatyti aktualią informaciją;
   - Pamatyti kavinės meniu;
   - Pamatyti patiekalų sąrašą;
3. Užsiregistruoti prie platformos;
4. Prisijungti prie platformos.

Narys galės:
1. Prisijungti prie platformos;
2. Atsijungti nuo platformos;
3. Palikti komentarą.

Administratorius galės:
1. Valdyti kavinę:
   - Patalpinti kavinės informaciją;
   - Atnaujinti kavinės informaciją;
   - Pašalinti kavinę;
2. Valdyti meniu:
   - Patalpinti meniu informaciją;
   - Atnaujinti meniu informaciją;
   - Pašalinti meniu;
3. Valdyti patiekalą:
   - Patalpinti patiekalo informaciją;
   - Atnaujinti patiekalo informaciją;
   - Pašalinti patiekalą.

# 2. Sistemos architektūra
Sistemai realizuoti buvo pasirinktos šios technologijos:
- Kliento pusei (angl. „Client-side“) – JavaScript React biblioteka;
- Serverio pusei (angl. „Server-side“) – ASP.NET Core karkasas. Duomenų bazei – PostgreSQL duomenų bazių valdymo sistema.

<div align="justify"> Šis technologijų paketas buvo pasirinktas, nes yra išvystytas šiuolaikinių kliento pusės bibliotekų integravimas bei suteikiama debesų kompiuterijai pritaikyta konfigūracijos sistema. </div>
<br>
<div align="justify"> Sistemos talpinimui yra naudojamas DigitalOcean servisas. Kiekviena sistemos dalis yra diegiama tame pačiame servise. Platforma pasiekiama per HTTPS protokolą. Duomenų manipuliavimui su duomenų baze yra reikalinga API, kuri taip pat pasiekiama per HTTPS protokolą. Pati API vykdo duomenų mainus su duomenų baze – tam naudojamas TCP/IP protokolas. Sistemos diegimo diagrama parodyta pav. nr. 2.1: </div>

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/c95c98c6-e7ce-403d-8d4d-232a2c83b38c)
<br>
2.1 pav. „Gardus maistas“ sistemos diegimo diagrama

# 3. Naudotojo sąsajos projektas
<div align="justify"> Šiame skyriuje pateikiami projektuojamos sąsajos langų „wireframes“ ir juos atitinkančios realizacijos langų iškarpos. </div>

## 3.1. Projektuojamos sąsajos „wireframes“
<div align="justify"> Projektuojamos sistemos naudotojo sąsajos langų „wireframes“ parodyti pav. nr. 3.1-3-6: </div>

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/7f48db6c-9283-4819-bc25-ac310dfe0a5c)
<br>
3.1 pav. Platformos „Pradžia“ „wireframe“

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/3a9b715b-e036-42e6-a33b-64045f3d798f)
<br>
3.2 pav. Platformos „Sukurti“ „wireframe“

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/d1e700cf-58b3-4a0c-8023-d9be51b6b4f1)
<br>
3.3 pav. Platformos „Kavinė“ „wireframe“

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/36b5877e-230f-441d-9889-d799be4fe575)
<br>
3.4 pav. Platformos „Redaguoti“ „wireframe“

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/0ae0f96a-2afd-491a-953b-67c69831924e)
<br>
3.5 pav. Platformos „Šalinti“ „wireframe“

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/52b37261-4972-4d32-9cfd-7669e1fcac7f)
<br>
3.6 pav. Platformos „Patiekalai“ „wireframe“

## 3.2. Realizacijos iškarpos
<div align="justify"> Projektuojamos sistemos realizacijos langų iškarpos parodytos pav. nr. 3.7-3.12: </div>

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/5df0a703-201b-46d4-8b92-ae6bb1d8f1c3)
<br>
3.7 pav. Platformos „Pradžia“ lango iškarpa

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/638d8ab9-940f-417e-a63c-37557f17e71b)
<br>
3.8 pav. Platformos „Sukurti“ lango iškarpa

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/f2dc1f4b-04be-497c-90df-170af4c34b89)
<br>
3.9 pav. Platformos „Kavinė“ lango iškarpa

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/7291baa1-29ce-49da-9f57-212eea2fdfc9)
<br>
3.10 pav. Platformos „Redaguoti“ lango iškarpa

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/d07399eb-5909-4a35-a358-4460eded4450)
<br>
3.11 pav. Platformos „Šalinti“ lango iškarpa

![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/4ec9a5e9-8e73-4924-b916-4aaf256bba8f)
<br>
3.12 pav. Platformos „Patiekalai“ lango iškarpa

# 4. API specifikacija
<div align="justify"> Šiame skyriuje pateikiami struktūriškai aprašyti API metodai, remiantis Twitter API specifikacijos pavyzdžiu. Svarbiausia informacija apie užklausų vykdymą pateikiama lentelėse. Taip pat aprašoma informacija apie galimas klaidas, kurios gali atsirasti apdorojant tam tikrą API užklausą. Užklausų lentelės parodomos žemiau: </div>
<br>

4.1 lentelė. GET ALL Restaurants specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/a013a276-8470-49c4-b915-7265f92f509a)

4.2 lentelė. GET ONE Restaurant specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/a7f0a824-88af-4400-99fd-b663de51bcfc)

4.3 lentelė. POST Restaurant specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/9e01173b-f49f-446b-85b4-669f55467ea4)

4.4 lentelė. PUT Restaurant specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/1f757518-eba7-44c4-9545-a287a9f19bf3)

4.5 lentelė. DELETE Restaurant specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/d9b96268-c6a3-40be-ac25-5f651a74e710)

4.6 lentelė. GET ALL Menus specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/8f718551-20d6-418d-a128-82938966904a)

4.7 lentelė. GET ONE Menu specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/b8e88081-c648-49e1-aded-fe88299a44b8)

4.8 lentelė. POST Menu specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/9233f529-9401-4467-ba2d-86d878df97cc)

4.9 lentelė. PUT Menu specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/74d6960d-cc25-4a61-97e6-137f1c24019f)

4.10 lentelė. DELETE Menu specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/49a38b6f-8ecc-4a84-a6a5-58e833ac14aa)

4.11 lentelė. GET ALL Meals specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/91bd3d77-3cdf-4236-b388-f66bf3879a86)

4.12 lentelė. GET ONE Meal specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/3a1b52a2-780a-42ee-8c85-343e291085d2)

4.13 lentelė. POST Meal specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/77fe1f36-a88c-480d-a7e2-3daf4f33c3bc)

4.14 lentelė. PUT Meal specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/2039b187-2c73-479f-b775-6e38a193b6b7)

4.15 lentelė. DELETE Meal specifikacija
<br>
![image](https://github.com/AdomasMacevicius/Gardus-maistas/assets/100299281/1c311b14-a268-4912-be3e-adcf7b8a29e3)

# Išvados
* Buvo realizuota serverio ir klientinė pusės, kurios naudoja API metodus komunikavimui su duomenų baze. Tarp sistemos objektų egzistuoja hierarchinis ryšys, kuris yra patogus šalinant aukščiausią hierarchijos objektą.
* API metodai buvo įgyvendinti vadovaujantis „Minimal API“ architektūra. Naudojant šią architektūrą nereikia kurti „Controller“ klasių, bei išvengiama papildomo programinio kodo.
* „JavaScript React“ biblioteka turi daug „imports“, kurie palengvina puslapių navigaciją ir vizualinį pateikimą.
* Funkciniai reikalavimai „Prisijungti“ ir „Registruotis“ nebuvo realizuoti. Kadangi šio funkcionalumo nėra, autentifikacija ir autorizacija veikia tik serverio pusėje.