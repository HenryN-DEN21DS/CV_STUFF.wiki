<html>
<body>
<!--StartFragment--><br class="Apple-interchange-newline">
Refinement: [1] Ontwerp maken voor het ontsluiten van Filenet data in BI (LOALJ-4389) [LOALJ-4567] Logica en bewerkingen uitzoeken die in het GeoDWH gebeuren rondom Filenet (en Sleutelkluis) (Henry en Wilco) Created: 12/Aug/2025  Updated: 11/Sep/2025
--
Status: | In Progress
Project: | RVB - IV-DataServices (Team 1)
Component/s: | None
Affects Version/s: | None
Fix Version/s: | None

<span style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">Generated at Fri Oct 03 08:26:07 CEST 2025 by Henry Niessen using Jira 10.3.9#10030009-sha1:eff8913ed2270ee44ab422c3609af4c4f36536d0.</span><!--EndFragment-->
</body>
</html>[Refinement: [1] Ontwerp maken voor het ontsluiten van Filenet data in BI](https://jira.rijksweb.nl/browse/LOALJ-4389) ([LOALJ-4389](https://jira.rijksweb.nl/browse/LOALJ-4389))
 [LOALJ-4567] [Logica en bewerkingen uitzoeken die in het GeoDWH gebeuren rondom Filenet (en Sleutelkluis) (Henry en Wilco)](https://jira.rijksweb.nl/browse/LOALJ-4567) Created: 12/Aug/2025  Updated: 11/Sep/2025
Status:	In Progress
Project:	[RVB - IV-DataServices (Team 1)](https://jira.rijksweb.nl/secure/BrowseProject.jspa?id=26400)
Component/s:	None
Affects Version/s:	None
Fix Version/s:	None

Type:	Sub-task	Priority:	0.Not determined
Reporter:	[Richard Siebeling](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=richard.siebeling%40rijksoverheid.nl)	Assignee:	[Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl)
Resolution:	Unresolved	Votes:	0
Labels:	None
Remaining Estimate:	9h
Time Spent:	Not Specified
Original Estimate:	20h

Attachments:	Zip Archive FileNet_csv-bestanden.zip     PNG File image-2025-08-12-09-18-42-073.png     PNG File image-2025-08-28-08-58-06-467.png     PNG File image-2025-09-08-12-11-03-398.png     PNG File image-2025-09-11-08-35-21-697.png     PNG File image-2025-09-11-08-37-18-800.png     PNG File image-2025-09-11-08-55-23-567.png     PNG File image-2025-09-11-08-56-30-211.png     PNG File image-2025-09-11-08-57-45-523.png     PNG File image-2025-09-11-08-58-29-176.png     PNG File image-2025-09-11-08-59-06-630.png     PNG File image-2025-09-11-09-02-10-762.png     PNG File image-2025-09-11-09-23-09-051.png     PNG File image-2025-09-11-09-24-50-507.png     PNG File image-2025-09-11-09-25-58-446.png     PNG File image-2025-09-11-10-20-57-492.png     PNG File image-2025-09-11-10-22-37-712.png    
Issue Links:	
Cloners
clones	[LOALJ-4482](https://jira.rijksweb.nl/browse/LOALJ-4482)	Logica en bewerkingen uitzoeken die i...	In Progress
Sprint:	sprint 86, Sprint 87, Sprint 88, Sprint 89 BI

 Description 	 
 

Van: Kruijff, Nico de <nico.kruijff@rijksoverheid.nl>
Verzonden: maandag 8 september 2025 10:28
Aan: Niessen, Henry <Henry.Niessen@rijksoverheid.nl>
CC: Oosterom, Wilco <Wilco.Oosterom@rijksoverheid.nl>
Onderwerp: RE: FileNet csv-bestanden t.b.v. vulling DWH

Hoi Henry,

V.w.b. de mogelijkheden tot het inrichten van koppelingen aan de Sleutelkluis en FileNet kun jij het beste even contact opnemen met Hilde Heijungs.

V.w.b. toegang tot de GitLab omgeving van Team 3 kun jij het beste even Thomas Koot benaderen.

Voor algemene GitLab informatie denk ik dat Jaap Berends een goede contactpersoon is.

Met vriendelijke groet,

 

(Nico) de Kruijff
Senior medewerker IV Data Services
............................................................................................

Sectie Data Services (DS)

Afdeling Informatie Voorziening (IV)

Directie Strategie & Digitalisering

Rijksvastgoedbedrijf

Ministerie van Volkshuisvesting en Ruimtlijke Ordening

 

St.-Jacobsstraat 16 l 3511 BS l Utrecht l Kamer 0.119
Postbus 16700 l 2500 BS l Den Haag
............................................................................................

M +31 6 1176 9981

E-mail [nico.kruijff@rijksoverheid.nl](mailto:nico.kruijff@rijksoverheid.nl)

............................................................................................

Werkdagen: maandag t/m vrijdag

 



 





 Comments 	 
Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]
In DWH_DATA wordt materialized view aangelegd .    Dat joinen via sleutel kluis

MV_FILENET_ORAEBS

 

SELECT vw_zaak.zaakkenmerk::character varying AS filenet_zaak_id,
    vw_zaak.sjabloonnaam,
    vw_zaak.organisatieonderdeel,
    vw_zaak.startdatum_zaak,
    vw_zaak.zaakstatus,
    vw_zaak.behandelaar_zaak,
    zaak.zaak_url,
    oraebs_project.oraebs_project_id,
    oraebs_project.oraebs_project_url,
    oraebs_project.oraebs_project_status,
    oraebs_contract.oraebs_contract_id,
    oraebs_contract.oraebs_contract_url,
    oraebs_contract.oraebs_contract_goedkeuringsstatus,
    st_setsrid(st_geomfromtext('POLYGON((2 2, 2 3, 3 3, 3 2, 2 2 )) '::text), 28992)::geometry(Polygon,28992) AS geom
   FROM stg_data.vw_zaak
     LEFT JOIN ( SELECT mv_sleutelpaar.object_1_id,
            string_agg(mv_sleutelpaar.object_2_id, ', '::text) AS oraebs_project_id,
            string_agg(mv_sleutelpaar.object_2_url, ', '::text) AS oraebs_project_url,
            string_agg(project.status::text, ', '::text) AS oraebs_project_status
           FROM dwh_data.mv_sleutelpaar
             LEFT JOIN ( SELECT DISTINCT project_1.nummer,
                    project_1.status
                   FROM stg_ebs.project project_1
                  WHERE project_1.project_afgeschermd::text <> 'Ja'::text) project ON mv_sleutelpaar.object_2_id = project.nummer::text
          WHERE mv_sleutelpaar.applicatie_1_naam = 'FILENET'::text AND mv_sleutelpaar.applicatie_2_naam = 'ORAEBS'::text AND mv_sleutelpaar.object_type_2_naam = 'PROJECT'::text
          GROUP BY mv_sleutelpaar.object_1_id) oraebs_project ON vw_zaak.zaakkenmerk::text = oraebs_project.object_1_id
     LEFT JOIN ( SELECT mv_sleutelpaar.object_1_id,
            string_agg(mv_sleutelpaar.object_2_id, ', '::text) AS oraebs_contract_id,
            string_agg(mv_sleutelpaar.object_2_url, ', '::text) AS oraebs_contract_url,
            string_agg(contract.goedkeuringsstatus::text, ', '::text) AS oraebs_contract_goedkeuringsstatus
           FROM dwh_data.mv_sleutelpaar
             LEFT JOIN ( SELECT DISTINCT pn_contract.nummer,
                    pn_contract.goedkeuringsstatus
                   FROM stg_ebs.pn_contract) contract ON mv_sleutelpaar.object_2_id = contract.nummer::text
          WHERE mv_sleutelpaar.applicatie_1_naam = 'FILENET'::text AND mv_sleutelpaar.applicatie_2_naam = 'ORAEBS'::text AND mv_sleutelpaar.object_type_2_naam = 'CONTRACT'::text
          GROUP BY mv_sleutelpaar.object_1_id) oraebs_contract ON vw_zaak.zaakkenmerk::text = oraebs_contract.object_1_id
     LEFT JOIN ( SELECT mv_sleutelpaar.object_1_id,
            mv_sleutelpaar.object_1_url AS zaak_url
           FROM dwh_data.mv_sleutelpaar
          WHERE mv_sleutelpaar.applicatie_1_naam = 'FILENET'::text
          GROUP BY mv_sleutelpaar.object_1_id, mv_sleutelpaar.object_1_url) zaak ON vw_zaak.zaakkenmerk::text = zaak.object_1_id;

Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]
Nico's csv file zaak via sqldeveloper import wizard (en aadrig met debugging) in database ONT CDW_ETL gelezen >



Filter op projecten, bovenste UTL_ZAAK genomen ter controle. 

  

 

kunnen  met deze data verkennen, maar ook laad issues verwachten. External tabel definitie is moeilijker. Met developer import data wizard kan meer direct gecompenseerd worden. 

Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]
Filenet heeft ook foreign Tables.  bron zijn csv's dus wordt file_fdw gebruikt !





Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]


Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]


Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 11/Sep/2025 ]
Sleutelkluis entiteiten.





 



Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 08/Sep/2025 ]


Comment by [Henry Niessen](https://jira.rijksweb.nl/secure/ViewProfile.jspa?name=Henry.Niessen%40rijksoverheid.nl) [ 02/Sep/2025 ]
– GEO_DWH ontsluiting naar HDA
SELECT
    organisatieonderdeel, zaakkenmerk, zaaknaam, zaakstatus, behandelaar_zaak, medebehandelaar_zaak, organisatie,
    startdatum_zaak,    datum_aangeboden_ter_afsluiting,    datum_afgesloten,    datum_definitief_afgesloten,    datum_vernietigd,
    zaakdeadline,    behandeltermijn,    ordeningscategorie,    zaaktype,    sjabloonnaam,    type_afscherming,    beperkt_zichtbaar,
    zaaklabels,    herinnering_op,    omschrijving,        zaak_relaties, 
    aantal_relaties (uit join met zaakrelaties)
FROM
    hda_geo_vw_zaak;
    
– staging van csv naar GEODWH DB Tabel        
    SELECT organisatieonderdeel, zaakkenmerk, zaaknaam, zaakstatus, behandelaar_zaak, medebehandelaar_zaak, organisatie, 
    startdatum_zaak, datum_aangeboden_ter_afsluiting, datum_afgesloten, datum_definitief_afgesloten, datum_vernietigd, 
    zaakdeadline, behandeltermijn, ordeningscategorie, zaaktype, 
    sjabloonnaam, type_afscherming, beperkt_zichtbaar, zaaklabels, herinnering_op, omschrijving, relatienaam_zaak, 
    
    nummer_van_de_kamer, 
    naam_afzender, externe_ids, zaakcommentaar, vorm, vindplaats, zaak_url
FROM stg_filenet.zaak;
      
    select zaak, zaak_relatie
    from stg_filenet.zaak_relatie
    
    – STG_DATA ....... 
    
     SELECT z.organisatieonderdeel,
    z.zaakkenmerk,
    z.zaaknaam,
    z.zaakstatus,
    z.behandelaar_zaak,
    z.medebehandelaar_zaak,
    z.organisatie,
    z.startdatum_zaak,
    z.datum_aangeboden_ter_afsluiting,
    z.datum_afgesloten,
    z.datum_definitief_afgesloten,
    z.datum_vernietigd,
    z.zaakdeadline,
    z.behandeltermijn,
    z.ordeningscategorie,
    z.zaaktype,
    z.sjabloonnaam,
    z.type_afscherming,
    z.beperkt_zichtbaar,
    z.zaaklabels,
    z.herinnering_op,
    z.omschrijving,
    COALESCE(zr.aantal_relaties, 0) AS aantal_relaties,
    zr.zaak_relaties
   FROM stg_data.vw_zaak z
     LEFT JOIN stg_data.vw_zaak_relatie zr ON z.zaakkenmerk = zr.zaak;
     
     
     
      SELECT zaak_alles.organisatieonderdeel,
    zaak_alles.zaakkenmerk,
    zaak_alles.zaaknaam,
    zaak_alles.zaakstatus,
    zaak_alles.behandelaar_zaak,
    zaak_alles.medebehandelaar_zaak,
    zaak_alles.organisatie,
    zaak_alles.startdatum_zaak,
    zaak_alles.datum_aangeboden_ter_afsluiting,
    zaak_alles.datum_afgesloten,
    zaak_alles.datum_definitief_afgesloten,
    zaak_alles.datum_vernietigd,
    zaak_alles.zaakdeadline,
    zaak_alles.behandeltermijn,
    zaak_alles.ordeningscategorie,
    zaak_alles.zaaktype,
    zaak_alles.sjabloonnaam,
    zaak_alles.type_afscherming,
    zaak_alles.beperkt_zichtbaar,
    zaak_alles.zaaklabels,
    zaak_alles.herinnering_op,
    zaak_alles.omschrijving
   FROM ( SELECT mv_zaak.organisatieonderdeel,
            mv_zaak.zaakkenmerk,
            mv_zaak.zaaknaam,
            mv_zaak.zaakstatus,
            mv_zaak.behandelaar_zaak,
            mv_zaak.medebehandelaar_zaak,
            mv_zaak.organisatie,
            mv_zaak.startdatum_zaak,
            mv_zaak.datum_aangeboden_ter_afsluiting,
            mv_zaak.datum_afgesloten,
            mv_zaak.datum_definitief_afgesloten,
            mv_zaak.datum_vernietigd,
            mv_zaak.zaakdeadline,
            mv_zaak.behandeltermijn,
            mv_zaak.ordeningscategorie,
            mv_zaak.zaaktype,
            mv_zaak.sjabloonnaam,
            mv_zaak.type_afscherming,
            mv_zaak.beperkt_zichtbaar,
            mv_zaak.zaaklabels,
            mv_zaak.herinnering_op,
            mv_zaak.omschrijving
           FROM stg_data.mv_zaak) zaak_alles;
     
      SELECT mv_zaak_relatie.zaak,
    mv_zaak_relatie.zaak_relaties,
    mv_zaak_relatie.aantal_relaties
   FROM stg_data.mv_zaak_relatie;

Generated at Fri Oct 03 08:26:07 CEST 2025 by Henry Niessen using Jira 10.3.9#10030009-sha1:eff8913ed2270ee44ab422c3609af4c4f36536d0.