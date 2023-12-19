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