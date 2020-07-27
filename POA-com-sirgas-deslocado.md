
## Carga 
Conforme `POA-NUM2.csv` de 12742305 bytes (13Mb) e SHA256 `1c413b2a13c10294e09fd8a767ebf9220a961b5ced3c7cbd17fb1d8e1fdd8178`, cedido  pela prefeitura de Porto Alegre com as especificações
> CONVERSÃO DE COORDENADAS: Sistema de Referência _SIRGAS 2000_; Projeção Cartográfica _TM-POA_
> +proj=tmerc +lat_0=0 +lon_0=-51 +k=0.999995 +x_0=300000 +y_0=5000000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs

A conversão e aquisição pode ser conseguida no PostGIS com as seguintes instruções:
```sql
CREATE TABLE poa_igor (
  OBJECTID int,
  Shape text, FeatureID int, ZOrder text, AnnotationClassID  text,
  Element text, SymbolID text, Status text, TextString text, 
  FontName text, FontSize text, Angle text, SE_ANNO_CAD_DATA text,
  Shape_Length text, Shape_Area text, X text, Y text
);
COPY poa_igor FROM '/home/peter/POA-NUM2.csv' CSV HEADER DELIMITER ';';

select max(srid) from spatial_ref_sys; -- 900913
INSERT into spatial_ref_sys (srid, auth_name, proj4text) VALUES
  ( 952000, 'TM-POA-2000', 
    '+proj=tmerc +lat_0=0 +lon_0=-51 +k=0.999995 +x_0=300000 +y_0=5000000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs'
  );
CREATE VIEW vw_poa_igor AS
  SELECT objectid, numeracao, 
         ST_Transform(  ST_SetSRID( ST_MakePoint(x,y), 952000 ), 4326) as geom
  FROM (
    SELECT objectid,  textstring numeracao, 
           replace(x,',','.')::float AS x, replace(y,',','.')::float AS y
    FROM poa_igor
  ) t
;
```

