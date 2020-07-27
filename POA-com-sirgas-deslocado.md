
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

-- Resumo da distribuição e duplicação de pontos:
SELECT substr(ghs,1,4) ghs4,
       round(avg(st_area( ST_GeomFromGeoHash(ghs), true)),2) avg_area,
       count(distinct ghs) n_distinct,
       count(*) n
FROM (select *, st_geohash(geom,9) AS ghs FROM vw_poa_igor) t
group by 1;
```

Com pontos representados por Geohashes de 9 casas, a área média dos Geohashes é da ordem de 20 m<sup>2</sup>, de modo que supondo células quadradas resulta em espaçamento da ordem de 4.5m entre células. 

ghs4 | avg_area_m2 | n_distinct |   n
------|----------|------------|-------
6fee |    19.65 |        194 |   194
 6fes |    19.68 |      58255 | 58972
 6fet |    19.69 |      76301 | 78318

Supondo pontos com precisão ligeiramente maior, 10 dígitos no Geohash (espaçamento de ~0.8m entre células), o número de duplicações é menor, fica reduzido ~0.4%.

 ghs4 | avg_area_m2 | n_distinct |   n
------|----------|------------|-------
 6fee |     0.61 |        194 |   194
 6fes |     0.61 |      58755 | 58972
 6fet |     0.62 |      78192 | 78318

## Salvando em GeoJSON

```sql
-- EXEMPLO DE EXPORTACAO PARA GEOJSON:

SELECT pg_catalog.pg_file_write(  -- no futuro automatizar funções de write
  '/tmp/pg_io/poa-igor_num2.geojson'
  , jsonb_pretty( geojson_collect_from_tablename('vw_poa_igor') )
  , false
);
```
-----

Lembretes: abaixo trechos da *library* publica utilizdos

```sql
 CREATE FUNCTION ROUND(float,int) RETURNS NUMERIC AS $$
    SELECT ROUND($1::numeric,$2);
 $$ language SQL IMMUTABLE;

create extension adminpack;

CREATE or replace FUNCTION geojson_collect_from_tablename(p_tbame text) RETURNS SETOF jsonb AS $f$
DECLARE
  q text;
BEGIN
  q := E'SELECT ST_AsGeoJSON(t1, \'geom\', 7, true)::jsonb AS x FROM '|| $1 || ' t1';
  q := E'SELECT jsonb_build_object(\'features\',jsonb_agg(x),\'type\',\'FeatureCollection\')  FROM ('|| q ||') t2 LIMIT 1';
  RETURN QUERY EXECUTE q;
END
$f$ language PLpgSQL IMMUTABLE;
```