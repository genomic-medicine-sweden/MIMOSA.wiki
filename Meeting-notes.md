**2026_04_27**

Notifications klar och släppt.

Jenny kan ladda ner från NGP, Örebros kontroll-stammar ligger inte där än dock. Mårten kollar med Jan.

Jenny kollar med QCMD angående att använda QC-utskicket. Hon letar även efter lämpligt utvärderingsdataset som är publicerade för Klebsiella och E.Coli.



**2026_03_30**

Notifications-del påbörjad (kommer i nästa version). Mailutskick inkluderad med nivåer av uppdatering (direkt, daglig, vecko).

Mårten delar Örebros körning av kontrollstammar (4 st), koordinerar med Jan. 

**2026_03_02**

Ny version släppt, (0.4). Inkluderar bl.a. drag and drop för uppdatering av metadata och feedback hur långt processering kommit. Fullständig lista finns i changelog.

Zenodo versionering infört.


**2025_12_15**

När nästa version (efter 0.2.0) kommer så kör vi om EQC-proverna parallellt i Örebro och Linköping för validering.

E.Coli-överföring stoppad. Jenny testar att föra över igen.

Mårten kontrollerar smtp-settings för NGP/lokalt. Halfdan skickar java-kod som han använt innan för auto-mail.

**2025_11_**



**2025_10_13**

E.coli och Klebsiella körda i JASEN. Två fel (kopplade till konfig). Halfdan rapporterar issue till JASEN.

Genomgång av datascheman.

Lite osäkerhet angående koppling via Bonsai. Mårten utreder vidare.



**2025_09_08**

Möte Göteborg 18/9. Mårten,Jenny och Halfdan. Mårten mailar Annelie Lago angående mall för presentation.

Release v0.1.0 - Installerad och testad i Linköping. Olivia hör av sig till Jens ang.  
Halfdan analyserar koden med copilot/ChatGPT. 
Jenny tar fram E.Coli testdata och Halfdan kör genom JASEN och delar.


**2025_06_19**

Genomgång av senaste ändringarna. Användarhantering och notifieringar implementerade.

Nästa möte preliminärt 7 augusti.



**2025_05_22**

Presentation 14 maj på Mikro GMS Workshop - succe.

Örebro fått (nästan alla) klebsiella filer.

Mårten och Olivia har möte med NGP (Jens och Per)

Halfdan har lite problem med att installera på en remote host. Ska felsöka med Linköpings IT.

Resultat från reportree sparas i temporär fil, tas bort vid uppladdning till databas. Bättre selektion av de likheter som behövs hämtas nu (och inte allt).
Lägger till avdelning i metadatan.


**2025_05_06**

Presentation 14 maj på Mikro GMS Workshop - riktat mot smittskydd. Jenny håller i presentation.
Jenny har hittat ytterligare testdata, Mårten skickar över länk för delning. 
Halvdan ska testa installationen ytterligare en gång på server, tidigare gjort på egen dator.
Status för JASEN och BONSAI på NGPn  (Mårten kollar via slack).


**2025_03_27**

Vissa installeringsproblem för Linköping. Får gamla interfacet. Nytt interface efter att images laddades och byggdes om men krånglar med koppling till Bonsai. Mårten testar installera allt på ny server i Örebro för att utesluta fel i kodbasen.

Olivia undersöker möjligheten att byta React mot next eller vite. Men först ska installationen gått bra i Linköping.

Olivia lägger upp ett skript i repot för rensning av en mongoDB. 

Jenny och Halfdan undersöker hur specifika vi måste vara med partitions (reporTree) när resultat presenteras. (hur agens-specifikt blir det t.ex.?)

Linköping har TB och Klebsiella som möjliga test-data-set. TB körs av fohm, Link och Lund (bl.a.), kan vara värt att testa. Fohm sköter klustring.

**2025_02_27**

Kollade QCMD MRSATP utskick data och klustring. Reportree (cgMLST) vs SNP (Linköpings flöde) ser bra ut jämfört med facit. Det är några bitar som behöver fixas innan Linköping kan testa MIMOSA med detta utskick. Ändringarna kommer vara klara innan nästa möte (4 veckor). Linköping skapar fejkad meta-data för utskicket.




**2024_12_19** 

**2024_11_07** 

Närvarande: Halfdan, Jenny, Olivia, Mårten

Linköping:
Har kört grapetree på exempeldata. Lite svårtolkat. Halfdan testar att köra ReporTree ( https://github.com/insapathogenomics/ReporTree ) som ger lite mer valmöjligheter för annotering av kluster/outbreak.

Örebro:
Fortsätter med front-end.


**2024_10_10**

Närvarande: Halfdan, Jenny, Paula, Olivia, Mårten

Örebro:
Fortsätter med frontend/backend.

Linköping:
1. Undersöker hierarkisk klustring (efter förslag från Lund). Enterobase implementation är bra start

2. Lägger till postnummer i JASEN (eller får någon i JASEN-teamet att göra det)

3. Testa implementering (när MIMOSA är på GMS-git, nästa vecka - mail/slack)



**2024_09_18**

Meeting Örebro, Linköping, Lund

* How Mimosa can access clustering distances

The plan for Mimosa is to build a cluster tree that grows with submitted samples?
Newly submitted samples are positioned in the clustertree. It is not realistic to cluster too many samples. A similarity cutoff could be specified. If samples are identical/very similar and outbreak warning is indicated.

The clustering will be indicative and needs validation with more accurate clustering possibly with Bonsai.

Agnostic approach?

* Mimosa access Bonsai API

Access Bonsai API through http://ip-adress:8001/docs. 

Bonsai använder Grapetree för att visualisera clustring

An issue is that Bonsai will not store any clustering information.
A set of samples can be provide to the custer API for clustering.
A cluster tree in Newick formmat wil be returned.


* Add clustering functionality to Jasen?

Could possibly use Jasen output directly

Can still use Bonsai for  quality check. Can add comments that can later be accessed by API.

* [Enterobase hierarcical clustering](https://enterobase.warwick.ac.uk/)

Hierarcical clustering, nomenclatur??

Entrobase hieracical clustering, funkar isåfall bara för cgmlst data

Gjorde Public Health England för 5 år sedan med snp data. Skapa mumericclustre(?). Är adressen identisk så är det inga skillnader.
Sträng med integers som man kan filtrera på.

https://enterobase.warwick.ac.uk/

Add clustergroup in Jasen ?

Hierarkisk clustering är på väg in i Jasen. Inom ett halvår kan Hierrkisk klustring vara på plats

* Linköping kolla på 
  - Kolla Jasen repot och se hur det är upplagt
  - Nextflow DSL2 används
  - Kolla hur Enterobase gör klustring


**2024_08_22**

Meeting in Örebro

Att:Paula, Jenny, Olivia, Mårten, Halfdan (on zoom)

* Status Bonsai
    Bonsai is running in Linköping now. Clustering not working (same in Örebro).
    Halfdan continues to liase with Lund to resolve clustering and the best practice to share data between Bonsai and MIMOSA. 

* Framtida "GMSprojekt" med MRSA och espla där all data kommer att skickas till NGP. Förbereda för detta i MIMOSA.

* Olivia made a short demo of the front-end of MIMOSA.

* Hur skapas alerten? Mailas ansvariga? Var sker detta? Direkt till feedback till den som laddar upp. 
Distansmått?



**2024_06_20**

Linköping: Setting up the link between JASEN and Bonsai. Markus/Lund noted that the LIMS-ID is missing, this may cause some problems. Bonsai merges LIMS-ID and sample ID to guarantee the uniqueness of this key. Halfdan will talk with Markus later today. Will ask about if/how Bonsai calculates closest samples automatically when new sample is added.
Have created a real data test-set with samples from QCMD. 

Örebro: Utökad anpassning för olika agens i front-end. Lagt på export-funktion. 

