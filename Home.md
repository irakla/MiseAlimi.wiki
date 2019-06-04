안녕하세요 미세먼지 알리미 위키 페이지 입니다.

디렉토리 구조입니다.

- app
  - manefest
    - AndroidManifest.xml : 앱설정 파일 입니다. 우리 앱의 경우 GPS정보를 사용합니다.
 - java
    - com.example
      - air_info.kt : fregment_air_info.xml에 해당하는 kt파일입니다.
      - amount_info.kt : 마찬가지로 fregment_amount_info.xml에 해당하는 kt파일입니다.
      - DownloaderForAirInfo.kt : 서버에서 대기질 json을 받아옵니다.
      - gps_list : activity_gps_list에 해당하는 kt파일입니다.
      - GPSStampAdapter : GPS좌표를 받았을때의 처리를 수행합니다.
      - GPSStamper : GPS좌표를 받아옵니다.
      - GPSTimelineManager : gps_list의 아이템을 배열로 저장합니다.
      - GPSTimeStamp.kt : gps_list의 아이템의 원소 하나하나를 의미합니다.
      - GPSTimeStampViewholder : gps_list를 보여주기 위해 필요한 kt파일입니다.
      - MainActivity.kt : 웹뷰를 보기위한 설정과 사용자 권한 허용을 하기위한 내용이 들어있습니다.
      - mainview : 웹뷰에서 넘겨준 데이터들과 슬라이드 기능을 위한 코드들이 있습니다.
      - PermissionManagaer : 사용자 권한 설정을 위한 코드들인데 MainActivity에서 사용합니다.
      - preferences : 설정화면 xml에 해당하는 kt파일입니다.
      - text_info.kt : fregment_text_info.xml에 해당하는 kt파일입니다.
      - TimelineDBHelper : 스마트폰 DB를 다룹니다.
 - generatedJava
 - res
    - drawable
    - layout : 앱이 보여지는 화면을 구성합니다.
      - activity_gps_list.xml : 사용자의 시간별 위치를 나열합니다.
      - activity_main.xml : content_main.xml에서 web view 태그의 내용입니다.
      - activity_mainview.xml :  미세먼지 정보를 볼수 있는 슬라이드들을 담고 있습니다. fragment로 시작하는 파일들이 담고 있는 슬라이드들입니다.
      - content_main.xml : 로그인 화면입니다. webview를 이용해서 activity_main의 내용을 보여줍니다.
      - fragment_air_info.xml : 대기중 정보를 자세하게 보여주는 슬라이드 입니다.
      - fragment_amount_info.xml : 사용자의 미세먼지 흡입량을 보여줍니다.
      - fragment_text_info.xml : 미세먼지 흡입량을 사용자가 이해하기 쉬운 용구를 이용해서 보여줍니다.
      - gps_cell.xml : activity_gps_list.xml에서 리스트의 아이템을 나타냅니다.
      - preferences.xml : 회원정보, 환경설 창인데 앞으로 사용하지 않을것 같습니다.
    - minimap
    - values
- build (건드리지 않습니다.)
- gradle (건드리지 않습니다.)

나머지 추가바랍니다.
