# TIL-Today-I-Learned-

## 2025-12-07
- GitHub 계정 생성
- TIL repo setup
- README 수정으로 첫 기록


# 🗒 TIL Log - AI VTuber Project

## 2025-12-07 — 초기 실행 및 환경 구축

- `Open-LLM-VTuber v1.2.1` 템플릿 기반 구동 성공
- Python 재설치 + uv로 환경 구성
- Groq API 연결 및 동작 확인
- ffmpeg 설치 후 TTS 음성 출력 정상화

문제 / 시행착오
- 실행은 되나 음성이 나오지 않음
- ffmpeg가 없어서 mp3→wav 변환이 실패한 것이 원인

해결
- ffmpeg 다운로드 → PATH 등록 → `ffmpeg -version` 출력 확인

알게 된 점
- uv = 파이썬 패키지/환경관리 도구 (pip 대체)
- ffmpeg는 오디오/비디오 인코딩 툴이며 TTS wav 출력에 필수
- Whisper_ASR = STT 모듈 (Speech-to-Text 변환을 의미)

---

## 2025-12-07 — STT / TTS 개념 이해

STT (Speech to Text)
- 음성을 텍스트로 변환
- Whisper 사용, 실시간 대화 기반 입력 처리

TTS (Text to Speech)
- 텍스트를 음성으로 변환
- Edge-TTS 사용 (무료 + 속도/품질 괜찮음)
- ElevenLabs는 품질 뛰어나나, 크레딧 소모 심하고 지속 사용 시 유료

결론
- 현재 비용을 고려하면 Edge-TTS가 최적
- 추후 필요 시 RVC/SoVITS로 보이스 커스텀 가능

---

## 2025-12-07 — Edge-TTS 실험

테스트한 보이스
- Ana, Jenny, Michelle 등
- JP 보이스는 영어 읽기 품질 낮아서 보류

음성 파라미터
- `rate` = 말 속도 (% 단위)
- `pitch` = 음 높낮이 (Hz 또는 % 단위)
- 너무 높이면 헬륨풍선 느낌

현재 결론
- Ana → 그나마 유녀 목소리임.

---

## 2025-12-07 — 모델과 자원 이해

Groq llama-3.3-70B
- 서버에서 실행되므로 PC 스펙과 무관하게 빠름
- 단 로컬에서 구동하려면 48GB~80GB VRAM 필요 → 현실적으로 불가

내 PC 환경
- 16GB RAM / AMD GPU (VRAM 적음)
- 로컬 LLM 현실적 한계: 7B (Q4~Q8)

무료 사용 정책
- Groq 무료 토큰 사용량은 매월 리셋
- 초과 시 중단되며 자동 과금되지 않음
- 장기 운영 위해 로컬 AI 필요

---

## 앞으로 기록 예정

- Live2D 캐릭터 교체
- RVC/SoVITS 보이스 모델 커스텀
- Token Usage Log + 최적화 코드
- 프롬프트 감정/톤 튜닝
