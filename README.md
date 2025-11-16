# postgis-dbscan-clustering-50m
Geospatial analysis with PostGIS using ST_ClusterDBSCAN (50m) to identify density areas across Spain

# 🗺 Project: Geospatial Clustering with PostGIS (DBSCAN – 50 meters)

This project applies **ST_ClusterDBSCAN** in PostGIS to identify dense clusters of points distributed across Spain, using a maximum distance of **50 meters** and a minimum of **3 points per cluster**.

The main goal is to generate **clean geospatial polygons** that represent the detected clusters, properly filter them, and merge overlapping polygons while maintaining full traceability between:

- original `cluster_id`  
- merged `cluster_id`  

---

## 🎯 Goals

- Detect geospatial clusters in very large datasets.  
- Create valid POLYGON/MULTIPOLYGON geometries from clusters.  
- Merge overlapping polygons.  
- Maintain point-level traceability: original cluster → merged cluster.  
- Produce a final layer useful for commercial, infrastructure or telecom analysis.

---

## 🧪 Technologies

- PostgreSQL  
- PostGIS  
- ST_ClusterDBSCAN  
- **EPSG:3035** projection (accurate metric distances)  
- QGIS for visualisation  

---

## 🧱 Project structure

/sql
└── 01_cluster_dbscan.sql
└── 02_polygons.sql
└── 03_merged_polygons.sql
└── 04_traceability.sql

/img
└── maps, QGIS screenshots

/docs
└── technical explanation


---

## 🧰 DBSCAN example query

```sql
SELECT 
    *,
    ST_ClusterDBSCAN(
        geom,
        eps := 50,
        minpoints := 3
    ) OVER () AS cluster_id
FROM puntos_3035;
