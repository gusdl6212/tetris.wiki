# 오픈소스 프로젝트
## 테트리스
가장 기본 구성만 있는 테트리스 오픈소스를 이용하여 수정, 기능 추가를 함
# 테트리스 구성 용어 목록
* arenaSweep()//가득 찬 블럭 제거
* collide()//테트리스 조각 멈춤
* createMatrix()맵의 제한 구역 설정
* createPiece()//블록 모양 생성
* drawMatrix()matrix의 모양을 만듬
* draw()//조각 그림 입힘
* update()//시간을 쪼개고,초가 지나면 조각 내림
* merge()//player값을 arena에 전달
* rotate()//테트리스 회전
* playerDrop()//방향 전환
* playerMove()블록 맵 밖으로 넘어가지 않게 설정
* playerReset()//테트리스 재 시작
* playerRotate()//옆면 회전 방지
* updateScore()// 점수 기능
* addEventListener()//방향 조작키 설정
* colors//테트리스 블록 색상
* player//플레이어 설정
# 수정,추가된 기능
* createPiece()//U자 모양 도형 추가
* start-button()//시작 버튼 추가
* quit-button()//종료 버튼 추가
* pause-button()//일시 정지 버튼 추가
* addEventListener()//조작키 변경