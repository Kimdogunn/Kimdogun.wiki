저는 부산 관광할 때 병원을 가야할 상황이 발생할 수 있으므로 부산에 있는 종합병원현황을 조사해보았습니다.

1. 국가공간정보포탈에서 부산의 경계지역 .shp 파일을 다운로드 하여 붙입니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/a7b23020-4509-494f-825c-bd12a40cc8b6)

2. 그러고 난 후 구글 위성 지도를 열어주고 좌표계를 설정하여 맞춰주었습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/f3f6d9f1-2bb4-414d-bbec-1ffbe45e1d05)

3. 공공데이터 포탈에서 부산 종합병원현황 테이블 자료를 다운받았습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/9fbf0439-1349-4cab-90ef-93746db20bc2)

4. 부산 종합병원현황 데이터를 레이어에 추가합니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/37c6d804-e03e-4fca-9ed8-eea477ea2fb9)

지도에 종합병원 위치가 표시되는 것을 확인할 수 있습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/9d3f28fe-84ac-417b-8b7e-78ce9ce44e0d)

5. 불러온 테이블자료와 shp파일 조인을 하였습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/919b187c-f9e9-4c88-89c6-d8b0da10ca21)

6. 지리참조자에서 구글 이미지를 통해 다운받은 부산지도를 열었습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/b20a88af-6808-405e-b58f-1fad05a44fe4)

7. 지오래퍼런스를 통하여 부산 경계면을 기준으로 gcp 10개를 찍었습니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/91633c1c-2620-4a0e-9219-6eee567cda46)

8. 지리참조자에서 지오래퍼런싱을 한 결과입니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/badca676-b4e3-4ac6-917d-f8ac7c651d01)

9. 투명도를 낮추어서 실제 지도와 조정된 gcp가 얼마나 차이나는지 비교합니다.
![image](https://github.com/Kimdogunn/Kimdogun/assets/144185844/87f21eb3-ae1e-47bb-bb29-75a4a001f857)

비교를 하면 사진에서 보이듯이 경계면에서 차이가 나는 것을 볼 수 있습니다.
차이가 나는 원인으로는 gcp를 찍을때 아무리 정밀하게 할려고 해도 지도와 이미지가 다르기 때문에 똑같은 위치에 찍지 못하여서 발생한 것으로 볼 수 있습니다.




