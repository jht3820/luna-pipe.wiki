 - 호출에 사용되는 파라미터 기본 값은 JSON형태의 암호화된 문자열입니다.
 - encryption 폴더의 lunaDplScrty.jar 파일을  사용하여 암호화를 진행합니다.
 - `Globals.data.salt`에 설정된 값에 따라 검증 코드가 동작됩니다.
   - 암호화 Salt 값이 변경되면 `globals.properties`, `LunaDplScrty.jar` 내부 값을 변경해야 합니다. 
 - 암호화 방법
   ```
     java -jar lunaDplScrty.jar etc 1
	   [output]
	   key setting: {"key":"암호화 처리되는 추가 부여 값"}
       암호화된 key 값
   ```