# The Final Project

--- 

## Issue:
1. Version conflict
  
  - The project is made from QGIS 3.44.3, which is a beta version.
  I'm using QIGS 3.40.13 LTS.

2. Layer Issue
  
  - Some of the layers are temporary. Including:

  | Layers | temporary |
  |---|---|
  |高雄大專學院| yes|
  |充電站| yes |
  |高雄大專院校_2km|yes|

  and so do their derivative layers like 國立中山大學、高雄醫學大學. I'm not able to view them as they are all blank.

## Fix:

Add back 大學.xml and 充電站.xml. 

Import them as Point2D in qgis, and create layers from those xml. Reproject them as 充電站_TWD97 with reproject TWD96 TM2 121

Any toolbox algorithm needs to be run with save file option. Otherwise its volatile.

## Modify:

Using heatmap to visualize the 充電站 density

Using Vector -> Analysis tools -> counts points in polygon to calculate the "count_stations_per_10k_youth"

- formula:
```python
( "NUMPOINTS" / "高雄20至40歲_20~40" ) * 10000
```

Using Vector -> Analysis tools -> counts points in polygon to calculate the "大學2km內充電站"

- Result:
  
| 學校名稱 | 學生數 | NUMPOINTS |
| :--- | :--- | :--- |
| 國立中山大學 | 10296 | 4 |
| 國立高雄師範大學 | 7219 | 19 |
| 國立高雄大學 | 5986 | 4 |
| 國立高雄餐旅大學 | 4929 | 4 |
| 國立高雄科技大學 | 27438 | 15 |
| 義守大學 | 11131 | 1 |
| 高雄醫學大學 | 6518 | 19 |
| 樹德科技大學 | 9131 | 2 |
| 輔英科技大學 | 9098 | 2 |
| 正修學校財團法人正修科技大學 | 16767 | 11 |
| 台鋼學校財團法人台鋼科技大學 | 2105 | 1 |
| 文藻學校財團法人文藻外語大學 | 7930 | 12 |
| 樹人醫護管理專科學校 | 7279 | 1 |
| 育英醫護管理專科學校 | 1991 | 14 |


# Slide

照片都放兩張，因為行政區的字很干擾