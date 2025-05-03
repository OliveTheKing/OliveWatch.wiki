Unreal 관련이 아닌 다른 트러블 슈팅한 내용을 적습니다.
ex. git 관련 이슈, confluence 관련 이슈 등...

## 1. 늦은 LFS 버전 적용으로 인한 binary-pointer 호환 문제 
(**TODO** : 추후 말투 및 문장 정돈 예정, 사전 지식 좀 더 자세히&정확하게 수정)

현상 : branch pull 받았더니 몇몇 LFS 파일이(umap, uasset) unstage 파일로 뜬다. 근데 delete도 안 되고, stash도 안 되고, commit 후 reset도 안 된다!

사전 지식 : lfs 작동 방식이 어떻게 되냐면, git에서 주고 받을 때(로컬 이야기 아님), lfs에 해당되는 파일은 해당 폴더에 존재하지 않음. 대신 lfs 오브젝트 관리용 폴더에 올라가고, 원래 있어야 하는 위치에는 lfs 오브젝트 관리용 폴더의 위치를 찾을 수 있는 포인터가 들어가 있는 거임. 로컬에서 이 포인터를 참조해서 원래 위치에 바이너리 파일을 채워넣는 거고.

원인 : 다른 사람들은 lfs가 아직 설정되지 않는 상태에서 .uasset를 수정/커밋했기 때문이다!
근데 lfs를 우리가 나중에 시작했잖아. 그럼 기존에는 binary였던 파일이 lfs로 적용되어 binary에서 pointer로 변해야하는데, 
migrate를 해야해. 내가 lfs를 적용한 뒤 migrate를 해서 올렸잖아. 그럼 그 파일들은 이미 binary에서 pointer로 변해. 근데 이 사이에 다른 사람들은 lfs migrate를 안 해서, 다른 사람들이 변경한 파일은 binary->pointer 전환이 안 된 거임. 즉, 저 수정 사항이 계속 뜨는 이유는 binary->pointer로 변환했다는 뜻임. 우리는 계속 lfs 버전을 쓰니까, 쟤네도 lfs 버전 fit하게 pointer로 바뀐 거지. 그래서 우리가 delete를 해도, stash를해도 ㅅㅂ 니네 lfs 버전 쓰잖, 변환해드리미. 하는 거임.

결론 : 
1. 님들 다 lfs 설치하고 초기화 하세요. 터미널에 이거 해.
git lfs install
git lfs pull
2. 그리고 한동안은 pr 날리기 전에
git lfs pull 받고 해.