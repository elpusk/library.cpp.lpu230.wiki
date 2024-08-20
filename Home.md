# **Welcome to the library.cpp.lpu230 wiki!**

이 프로그램은 [coffee framework](https://github.com/elpusk/publish.framework.coffee/wiki) v1.11 다음 버전.
debian12 용 lpu237 sdk 가 필요하여, 검토 중, 지속적으로 HID interrupt transfer 의 polling 을 해 줄 프로세스 필요성이 제기 되었음.
본 프로젝트는 The MIT License (MIT)를 따름.

따라서 기존 windows 에서 사용되던 [NDM](https://github.com/elpusk/public.lpu237.software/wiki) 또는 개발 중 이었던 [coffee framework](https://github.com/elpusk/publish.framework.coffee/wiki)를 재사용 할 것을 검토하였음.
검토 결과, [NDM](https://github.com/elpusk/public.lpu237.software/wiki)은 기존 windows 에서 발생한 권한 문제 해결이 불가능하여 제외되고,
개발 중 이었던 [coffee framework](https://github.com/elpusk/publish.framework.coffee/wiki)의 기존 개발 진행을 중단 후,
아래와 같은 작업을 진행하도록 함.

## 진행 작업
- 코드를 코드 레벨에서 windows 와 linux 를 지원 할 수 있도록 수정.
- 기존 TLS 1.2 지원을 TLS 1.3 지원으로 변경.
- 기존 windows sdk 에서 지원하던 SDK를 coffeeframewok 으로 개발.
  + tg_lpu237_dll.dll or libtg_lpu237_dll.so 버전 v6.ㅌ 개발.
    * vender-defined HID interface를 이용해서 MSR 읽기를 지원하는 dynamic library.
    * v1.x 는 Windows API 직접 호출해서 사용하는 방식(direct 방식).
    * v2.x 는 없음
    * v3.x 는 [NDM](https://github.com/elpusk/public.lpu237.software/wiki) 을 이용하는 방식(ndm 방식).
    * v4.x 는 tg_lpu237_dll.ini 를 통해, ndm 방식과 direct 방식을 선택 가능한 버전.
    * v5.x 는 v4.x 에 암호화 기능 있는 MSR 의 암호화 데이터 읽는 기능이 추가된 버전.
    * v6.x 는 elpusk-hid-d(또는 elpusk-hid-d.exe) 의 websocket server 를 이용하는 방식(cf 방식).

## 기존 [coffee framework](https://github.com/elpusk/publish.framework.coffee/wiki) v1.11 과 비교.
- coffee_manager.exe 가 elpusk-hid-d.exe(리눅스에서는 elpusk-hid-d)로 변경.
- coffee_config.exe 기능은 elpusk-hid-d.exe 로 이동되고, coffee_config.exe 은 삭제됨.