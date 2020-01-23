Welcome to the Arduini_uno wiki!
# 1.
## Arduino_uno debug
### Arduino uno -> Debugger mode
1. RESET_EN 단절 -> 전원을 다시 킨다.
2. AtmelStudio 에서 솔루션을 하나 생성한 후 솔루션 우클릭 -> properties -> tool -> (Debugger 가 연결되어 있을 때) interface : debugWIRE 선택.
3. AtmelStudio 에서 Start Debugging 실행 후 OK 선택.
### Debugger mode -> Arduino_uno
1. tool -> Device programming -> interface : ISP -> Apply -> Read 를 실행하면 오류가 난다 (디버거 모드이기 때문에)
2. RESER_EN 을 연결 안 한 상태 -> Start Debugging -> Debug 탭 -> Disable debugWIRE and close 선택.
3. Tool -> Device programming -> ISP(apply) ->Read -> Memories 탭 -> Flash 에 bootloader (program) -> RESET_EN 다시 연결.
* 부트로더는 이두이노 폴더의 `hardware/arduino/avr/bootloaders/optiboot/optiboot_atmega328.hex`로 함 (CPU 가 atmega328 일 경우) 


# 2.
## Linux kernel 
### make
1. 설치할 것들. 
 make-kpkg --initrd --revision=1.0 kernel_image
 apt install libssl-dev
