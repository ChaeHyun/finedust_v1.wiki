## Server API

+ STATION Info
  + 미세먼지 측정소 정보를 가져온다.
   ```url
     http://openapi.airkorea.or.kr/openapi/services/rest
	/MsrstnInfoInqireSvc
	/getNearbyMsrstnList
	&tmX=
	&tmY=
	&pageNo=1
	&numOfRows=10
	&_returnType=json
	&ServiceKey=[SERVIECE_KEY]
   ```
+ DATA (STATION 이름 필요)
  + 해당 측정소에서 측정한 대기오염정보를 가져온다.
   ```url
	http://openapi.airkorea.or.kr/openapi/services/rest
	/ArpltnInforInqireSvc
	/getMsrstnAcctoRltmMesureDnsty
	&dataTerm=daily
	&pageNo=1
	&numOfRows=10
	&ver=1.3
	&_returnType=json
	&stationName=[STATION_NAME]
	&ServiceKey=[SERVIECE_KEY]
   ```

+ DAUM API
  + WGS84 to TM좌표로 변환한다.
   ```url
	https://apis.daum.net/local/geo/transcoord
	?apikey=[SERVICE_KEY]
	&fromCoord=wgs84
	&x=
	&y=
	&toCoord=TM
	&output=json
   ```