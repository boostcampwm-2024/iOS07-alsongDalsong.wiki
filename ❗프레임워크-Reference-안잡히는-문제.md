<img width="808" alt="image4" src="https://github.com/user-attachments/assets/d4ad478d-afb3-4575-b9ea-360c403283bc">
위와 같은 에러 대처법입니다.

ASAudioKit, ASMusicKit이 들어가 있어야 하는데 ASMusicKit이 참조되지 않고 있는  것을 확인할 수 있습니다.

<img width="817" alt="image5" src="https://github.com/user-attachments/assets/ca3ae910-1626-4a1c-9781-116fa6629357">

Frameworks에도 빈 파일로 뜹니다..

<img width="1473" alt="image6" src="https://github.com/user-attachments/assets/fc8e16bb-cc71-46ce-aceb-cbb83db3bf8c">

Add Files to.. 를 해 줍니다.

<img width="985" alt="image7" src="https://github.com/user-attachments/assets/37c3cae9-2365-4ce2-93e8-f1f3b2087e68">

정상적으로 pull이 되었다면 ASMusicKit은 폴더에 있긴 합니다.

<img width="467" alt="image8" src="https://github.com/user-attachments/assets/19b05c73-4c21-467a-80e9-3483a5cf0124">

ASMusicKit.xcodeproj를 Add해 줍니다. Action은 Reference로 선택합니다.

<img width="648" alt="image9" src="https://github.com/user-attachments/assets/350b68ad-55ea-4b5c-895e-7947097248ef">

짜잔- 바로 생깁니다.

<img width="814" alt="image10" src="https://github.com/user-attachments/assets/0c668d9f-cb86-4b1f-a4d1-75a233b97302">

Frameworks에서 빈 파일은 지우고 ASMusicKit을 새로 선택해 줍니다.
<img width="998" alt="image11" src="https://github.com/user-attachments/assets/1f7dd572-d3ac-4ff1-b689-a7d4962fc641">

<img width="932" alt="image12" src="https://github.com/user-attachments/assets/f870880d-3c0b-4fa2-a24a-fe17fff3741a">

빌드 ㄱㄱ

### 변경사항과 문제점

프레임워크를 새로 가져와서 레퍼런스했기 때문에 GUID가 바뀐 것을 확인할 수 있습니다.(8D4F31772CE3806C00E13720 → 1BA959FC2CE48C81008AD761)

<img width="1250" alt="image13" src="https://github.com/user-attachments/assets/2fd3e700-9002-4415-8b6a-7eed47e44988">

GUID는 xcodeproj 파일에서 사용하는 고유 식별자라고 합니다. 

문제점이 나타나기도 합니다.

<img width="1254" alt="image14" src="https://github.com/user-attachments/assets/373558ca-dcc8-471e-ba94-04b05089e340">

새로 추가한 ASMusicKit이 추가되었지만 기존의 8D4F31772CE3806C00E13720를 사용하는 ASMusicKit은 삭제되지 않았습니다.

<img width="1249" alt="image15" src="https://github.com/user-attachments/assets/b6b5dbf9-79bf-4e59-b95a-33955f7d426b">

여기도 그렇구요.

어떻게 해결하죠…? Tuist를 쓰는 이유가 여기 있는 것 같습니다..
