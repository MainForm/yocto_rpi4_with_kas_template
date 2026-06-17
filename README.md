# Raspberry Pi 4 Yocto Project with kas

Raspberry Pi 4 64-bit용 Yocto 이미지를 `kas`로 재현 가능하게 빌드하기 위한 템플릿 저장소입니다.

현재 설정은 다음 구성을 사용합니다.

- Yocto Project: `scarthgap`
- Target machine: `raspberrypi4-64`
- Distribution: `poky`
- Image target: `core-image-base`
- Enabled layers:
  - `poky`
  - `meta-openembedded`
  - `meta-raspberrypi`

## Requirements

Ubuntu 22.04 기준으로 Yocto 빌드에 필요한 호스트 패키지를 설치합니다.

```bash
sudo apt update
sudo apt install \
  build-essential chrpath cpio debianutils diffstat file gawk gcc git \
  iputils-ping libacl1 liblz4-tool locales python3 python3-git \
  python3-jinja2 python3-pexpect python3-pip python3-subunit socat \
  texinfo unzip wget xz-utils zstd
```

`kas`는 `pipx`로 설치하는 것을 권장합니다.

```bash
sudo apt install pipx
pipx ensurepath
pipx install kas
```

새 터미널을 열거나 shell 설정을 다시 불러온 뒤 `kas`가 실행되는지 확인합니다.

```bash
kas --version
```

## Repository Layout

```text
.
├── kas-rpi4.yml      # kas 빌드 설정
├── README.md
├── build/            # kas/bitbake 빌드 디렉터리
└── sources/          # kas가 내려받는 Yocto layer 저장소
```

`build/`와 `sources/`는 빌드 과정에서 생성되거나 갱신되는 작업 디렉터리입니다.

## Initialize Sources

처음 실행할 때 `kas`가 `kas-rpi4.yml`에 정의된 layer를 `sources/` 아래로 내려받습니다.

```bash
kas checkout kas-rpi4.yml
```

이미 checkout 된 상태에서 layer를 최신 상태로 맞추고 싶을 때도 같은 명령을 사용할 수 있습니다.

## Build Image

Raspberry Pi 4용 `core-image-base` 이미지를 빌드합니다.

```bash
kas build kas-rpi4.yml
```

빌드가 끝나면 결과 이미지는 보통 다음 경로에 생성됩니다.

```text
build/tmp/deploy/images/raspberrypi4-64/
```

이 설정은 `IMAGE_FSTYPES += "wic.bz2"`를 포함하므로, SD 카드에 기록할 수 있는 `.wic.bz2` 이미지가 생성됩니다.

## Enter BitBake Shell

직접 `bitbake` 명령을 실행하거나 빌드 환경을 확인하려면 kas shell에 진입합니다.

```bash
kas shell kas-rpi4.yml
```

shell 안에서 예를 들어 다음처럼 실행할 수 있습니다.

```bash
bitbake core-image-base
bitbake-layers show-layers
bitbake -e core-image-base | less
```

## Flash Image to SD Card

생성된 `.wic.bz2` 이미지를 SD 카드에 기록합니다. `/dev/sdX`는 실제 SD 카드 장치명으로 바꿔야 합니다.

```bash
sudo bmaptool copy \
  build/tmp/deploy/images/raspberrypi4-64/core-image-base-raspberrypi4-64.rootfs.wic.bz2 \
  /dev/sdX
```

`bmaptool`이 없다면 설치합니다.

```bash
sudo apt install bmap-tools
```

장치명을 잘못 지정하면 디스크 데이터가 삭제될 수 있으므로 `lsblk`로 대상 장치를 먼저 확인하세요.

## Configuration Notes

`kas-rpi4.yml`의 주요 설정은 다음과 같습니다.

- `ENABLE_UART = "1"`: Raspberry Pi UART 활성화
- `GPU_MEM = "64"`: GPU 메모리 64 MB 설정
- `IMAGE_FSTYPES += "wic.bz2"`: 압축된 WIC 이미지 생성
- `LICENSE_FLAGS_ACCEPTED += "synaptics-killswitch"`: Raspberry Pi 관련 펌웨어 라이선스 플래그 허용

## Clean Build

빌드 결과물을 정리하고 다시 빌드하려면 상황에 맞게 아래 명령을 사용합니다.

```bash
kas shell kas-rpi4.yml
bitbake -c clean core-image-base
bitbake core-image-base
```

완전히 새로 시작하려면 `build/` 디렉터리를 삭제한 뒤 다시 빌드할 수도 있습니다.

```bash
rm -rf build
kas build kas-rpi4.yml
```
