(1) Setting up spread-sheet files
I want to display places of library in Busan and searched 국립중앙도서관 and went to 도서관 정보. From there, there was a list of library places in every city and I download Busan library excel file. And I put excel files into x-ray map web and change it into shp and brought it into QGIS.
 
![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/6d02281f-d72a-4e99-bba1-4591a737dcf1)



In QGIS ,open street map and bring 시군구_5181 and make a group 1. After that I went to add Delimited text and chose manage layer toolbar . Next step is Data Source manager>delimited text >browse>put x-ray.xlsx and selected first record field names and detect field types and clicked add.Appeared as it shown in figure below.
 
 
![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/ee326973-3853-489a-854a-2dcd1155f494)
![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/2af6f98d-b71a-49ba-9307-2f815e350fa4)
![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/9c70c521-acff-4528-9d39-42345327a3f3)

 

(2)Bringing shp file
Search bar-개발제한 지역> 부산 shp data file download
In Qgis,clicked plugins>manage and install plugins>installed>select Geo-reference GDAL
Shp appear as in figure.


![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/7325e34a-c179-4f51-93f4-54ebb2b54042)

 
3. Doing Geo-reference
Went to search bar and got 부산도시 image which is good to do geo-reference.
Raster>Geo-reference>transformation settings> select point in image and on map to appear it right place by using coordinates. After selecting coordinates can see the errors and can re-selected the point if error is high. As my opinion, until 5.058 is fine . Also have to select more than two points to get a good Geo-reference. Clicked start Geo-referencing and got the good Geo-reference.
 
 
![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/fb1b7f20-e8cb-4480-ae6f-77b8224df62b)

![image](https://github.com/NayPhoneKhant/Nay-Phone-Khant/assets/144185873/0c98a66c-6aee-4c59-9317-5072cf0817c8)

