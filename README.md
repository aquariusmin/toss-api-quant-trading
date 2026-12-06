# tqt: 토스증권 Open API 퀀트 트레이딩 봇

국내(KRX)·미국 주식을 백테스트 → 페이퍼 트레이딩 → 실거래 순서로 자동매매하는 봇이에요.
텔레그램·디스코드 알림이랑 웹 대시보드가 붙어 있어서, 라즈베리파이에 올려두고
휴대폰으로 확인하고 정지할 수 있습니다.

```
전략(논문 기반)  →  리스크 한도  →  브로커(paper | live)  →  토스 Open API
       ↓                 ↓                  ↓
   백테스트 검증      킬 스위치        텔레그램 + 대시보드
```

---

## 먼저 솔직하게: "아무것도 안 하고 돈 벌기"에 대해

목표를 그렇게 잡았으니, 이 코드가 실제로 해줄 수 있는 것과 못 하는 것을
먼저 적어둘게요.

이 봇이 해주는 일은 이거예요. 검증된 규칙을 사람 손 안 대고, 감정 없이, 비용을 정확히
계산하면서, 리스크 한도를 안 어기고 매달 실행합니다. 자동화가 실제로 이기는 건
더 좋은 예측이 아니라 일관성이에요. 사람은 하락장에서 규칙을 어기는데, 봇은 안 어기거든요.

해줄 수 없는 건 수익 보장입니다. 아래 백테스트에서 제일 좋은 전략도
2022년에는 손실이었고, 최대 낙폭은 -14%였어요. 시드 100만원이면 잘 되는 해에
연 5~10만원 정도예요. **자동매매로 돈을 버는 건 매매가 자동이라서가 아니라,
자동화한 규칙에 우위(edge)가 있어서입니다.** 우위 없는 전략을 자동화하면
그냥 손실을 자동화하게 돼요.

그래서 이 프로젝트에는 제가 새로 발명한 전략이 하나도 없습니다.
전부 10년 넘게 공개되어 검증된 논문·서적의 규칙이에요(→ [참고 문헌](#참고-문헌)).
비용은 추측하지 않고 이 계좌의 실제 수수료율을 API에서 읽어와서 계산하고,
성과는 인샘플이 아니라 walk-forward 아웃오브샘플로 보고합니다.
코드의 꽤 많은 부분이 낙폭을 줄이는 데 들어가 있어요. 수익률보다 살아남는 게
먼저라고 생각해서요.

**세 단계를 건너뛰지 마세요.** 백테스트 → 페이퍼(최소 1개월) → 소액 실거래 순서입니다.

---

## 1. 빠른 시작

패키지 관리는 [uv](https://docs.astral.sh/uv/)를 써요.

```bash
# uv 설치 (없다면)
curl -LsSf https://astral.sh/uv/install.sh | sh

git clone https://github.com/aquariusmin/toss-api-quant-trading
cd toss-api-quant-trading

uv sync                   # uv.lock 그대로 .venv 구성 (가상환경 활성화 불필요)

cp .env.example .env      # 값 채우기 (아래 참고)
uv run tqt doctor         # 설정 점검 — 여기서 전부 OK가 나와야 합니다
uv run tqt data sync      # 시세 16년치 내려받기 (약 1분)
uv run tqt backtest run --sleeve kr-global-etf --all
```

> 모든 명령은 앞에 `uv run` 을 붙여요 (`uv run tqt ...`, `uv run pytest`).
> 가상환경을 activate 하지 않아도 프로젝트 환경이 그대로 쓰입니다.
> 의존성 추가는 `uv add <pkg>`, 테스트용은 `uv add --group test <pkg>` 로 하세요.
> `pyproject.toml` 을 손으로 고치면 `uv.lock` 이 어긋나요. 자세한 규칙은
> [CLAUDE.md](CLAUDE.md)에 있습니다.

### `.env` 채우기

| 키 | 얻는 곳 |
|---|---|
| `toss_client_id`, `toss_client_secret` | 토스증권 WTS → 설정 → Open API |
| `toss_bank_account` | 종합매매 계좌번호 (숫자만) |
| `TELEGRAM_BOT_TOKEN` | 텔레그램 `@BotFather` 에서 봇 생성 |
| `TELEGRAM_CHAT_ID` | **숫자 ID입니다.** 봇에게 아무 말이나 보낸 뒤 `uv run tqt telegram-id --write` |
| `DISCORD_WEBHOOK_URL` | 서버 설정 → 연동 → 웹후크 |
| `TQT_DASHBOARD_TOKEN` | `openssl rand -hex 24` 로 생성 |

> **허용 IP는 꼭 등록해야 해요.** 토스는 등록 안 된 IP에서 오는 호출을 403으로 막습니다.
> 설정 → Open API → 허용 IP 관리에 봇이 돌아가는 서버의 공인 IP를 넣으세요.
> 집 인터넷은 IP가 바뀌어서, 봇이 30분마다 확인하고 바뀌면 텔레그램으로 알려줘요
> (`uv run tqt doctor` 에서도 확인할 수 있어요).

---

## 2. 3단계 로드맵

### 1단계: 백테스트 (지금 바로)

```bash
uv run tqt data sync                                              # 시세 수집
uv run tqt backtest run --sleeve kr-global-etf --all               # 전략 비교
uv run tqt backtest walkforward --sleeve kr-global-etf --strategy faber   # ★ 아웃오브샘플
uv run tqt backtest sweep --param sma_days --values 100,150,200,250,300  # 파라미터 민감도
uv run tqt backtest plan                                          # 포트폴리오 전체
```

다음 단계로 넘어가는 조건은 walk-forward 아웃오브샘플에서 최대낙폭이 내가 견딜 수
있는 수준이고, `decay` 비율이 1.0 근처일 때예요. decay가 0.5 이하면 과최적화입니다.

### 2단계: 페이퍼 트레이딩 (최소 1개월)

`.env` 에 `TQT_MODE=paper` (기본값).

```bash
uv run tqt paper reset --cash 1000000     # 가상 100만원으로 시작
uv run tqt cycle --force                  # 지금 즉시 한 번 돌려보기
uv run tqt run --dashboard                # 스케줄러 + 대시보드 상시 실행
```

페이퍼도 실제 토스 호가창 기준으로 체결시켜요. 매수는 실제 최우선 매도호가를,
매도는 최우선 매수호가를 치기 때문에 스프레드 비용이 그대로 들어갑니다.
수수료·세금·환전 비용도 실계좌와 같은 요율이에요.

다음 단계로 넘어가는 조건은 이렇습니다. 한 달 이상 무중단 실행, 리밸런싱 최소 1회 정상 수행,
텔레그램 알림 정상, 원장(주문·체결)이 예상과 일치.

### 3단계: 실거래 (소액부터)

```bash
# .env 에 두 줄이 모두 있어야 합니다 — 오타로 실거래가 켜지는 것을 막기 위한 장치
TQT_MODE=live
TQT_LIVE_CONFIRM=I_UNDERSTAND_REAL_MONEY
```

```bash
uv run tqt doctor          # 반드시 전부 OK
uv run tqt status          # 계좌 확인
uv run tqt run --dashboard
```

→ 넘어가기 전에 [실거래 체크리스트](#실거래-체크리스트)를 꼭 확인하세요.

---

## 3. 실측 백테스트 결과

국내 상장 글로벌 ETF 8종 + 국고채 2종, 2011-01 ~ 2026-08, 시드 100만원으로 돌렸어요.
토스 실제 수수료(국내 0.015%), 슬리피지 10bp, 원 단위 정수 주식, 다음날 시가 체결을 반영했습니다.

| 전략 | CAGR | 변동성 | Sharpe | 최대낙폭 | Calmar | 연 회전율 | 비용/원금 |
|---|---|---|---|---|---|---|---|
| 매수보유 (벤치마크) | 8.94% | 11.2% | 0.84 | **-20.1%** | 0.44 | 0.25회 | 0.1% |
| **Faber 이동평균** | 5.73% | **6.5%** | **0.92** | **-14.5%** | 0.40 | 2.98회 | 1.0% |
| 듀얼 모멘텀 | 7.60% | 16.9% | 0.53 | -30.5% | 0.25 | 4.70회 | 1.7% |
| VAA | 10.61% | 18.3% | 0.66 | -40.6% | 0.26 | 10.0회 | 4.2% |

### Walk-forward 아웃오브샘플 (5년 학습 / 2년 검증)

| 전략 | 인샘플 CAGR | **OOS CAGR** | OOS Sharpe | OOS 최대낙폭 | decay |
|---|---|---|---|---|---|
| Faber | 5.73% | **7.36%** | 1.01 | -14.1% | ×1.28 |
| 듀얼 모멘텀 | 7.60% | 7.57% | 0.49 | -30.5% | ×1.00 |
| 매수보유 | 8.94% | 11.10% | 0.97 | -20.1% | ×1.24 |

decay가 모두 1.0 이상이라 과최적화 흔적은 없어요. 사실 당연한 결과이기도 합니다.
이 전략들에는 제가 이 데이터에 맞춰 튜닝한 파라미터가 없거든요.

### 이 숫자를 보면서 알아둘 것

1. **CAGR로는 매수보유가 이겨요.** 전술적 배분(Faber)은 수익률을 내주고 낙폭을 줄이는 쪽입니다.
   -14% vs -20%가 -3%p의 CAGR만큼 가치가 있는지는 각자 성향 문제예요.
   저는 소액 검증 단계에서는 "계속 켜둘 수 있는" 쪽이 중요하다고 봐서 Faber에 비중을 더 줬습니다.
2. **2022년에는 전부 손실이었어요.** Faber -2.7%, 듀얼모멘텀 -9.7%. 주식이랑 장기채가
   같이 빠지면 숨을 곳이 없더라구요. 이런 해는 또 옵니다.
3. **VAA는 CAGR이 제일 높지만 낙폭 -40%, 회전율 10회예요.** 원금의 4.2%를
   비용으로 씁니다. 그래서 기본 배분에서 뺐어요.
4. **미국 상장 ETF는 자주 거래하면 안 돼요.** 같은 전략을 미국 슬리브에 돌리면
   비용이 원금의 16~43%까지 갑니다 (수수료 0.1% + 환전 0.1%). 그래서 기본 배분에서는
   자주 거래하는 전략을 국내 상장 ETF(S&P500·나스닥100 포함)에만 써요.

> 주의: 유니버스가 "오늘 존재하는 ETF"로 짜여 있어서 생존 편향이 약간 있어요.
> 상장폐지된 ETF는 안 들어가 있습니다. 대형 지수 ETF라 영향은 작지만 0은 아니에요.

---

## 4. 기본 포트폴리오

`config/portfolio.toml` 에서 고치면 돼요. 기본값은 이렇습니다.

| 비중 | 슬리브 | 전략 | 왜 |
|---|---|---|---|
| 50% | 국내상장 글로벌 ETF | Faber 이동평균 | 낙폭 최소, Sharpe 최고 |
| 25% | 국내상장 글로벌 ETF | 듀얼 모멘텀 | Faber와 신호가 달라 분산 효과 |
| 25% | 미국상장 ETF | 매수보유 | 회전율 0.12회 → 비싼 미국 수수료 영향 없음 |

전략을 여러 개 같이 돌리는 이유는 한 전략이 부진할 때 다른 전략이 받쳐줘서 합친
곡선이 더 매끄러워지기 때문이에요. 하나가 조용히 망가져도 계좌 전체가 날아가지는 않습니다.

---

## 5. 리스크 장치

| 장치 | 기본값 | 설명 |
|---|---|---|
| 킬 스위치 | — | 텔레그램 `/halt`, 대시보드 버튼, `uv run tqt halt`. **SQLite에 저장되어 재부팅에도 유지됩니다.** |
| 일일 손실 한도 | -3% | 넘으면 당일 자동 정지 (다음날 자동 해제) |
| 종목당 비중 | 20% | 국고채·현금성 자산은 예외(60%) |
| 총 주식 비중 | 100% | **미수·레버리지 절대 사용 안 함** |
| 일일 주문 한도 | 40건 | 버그로 인한 주문 폭주 차단 |
| 매수 유의종목 차단 | — | 정리매매·투자경고·투자위험·단기과열 종목은 매수 거부 |
| 매도 가능 수량 확인 | — | T+2 미결제 수량은 매도 시도하지 않음 |
| 호가단위 반올림 | — | KRX 호가단위에 맞춰 정정 (매수는 올림, 매도는 내림) |
| 주문 멱등성 | — | 모든 주문에 `clientOrderId` → 타임아웃 재시도가 중복 주문이 되지 않음 |
| IP 변경 감시 | 30분 | 공인 IP가 바뀌면 텔레그램 경고 (403 차단 전에) |

---

## 6. 명령어

```bash
# 진단 · 계좌
uv run tqt doctor                 # 실행 전 점검 (제일 먼저 쓸 명령)
uv run tqt accounts               # 계좌 목록, accountSeq 확인
uv run tqt costs                  # 내 계좌 실제 수수료율
uv run tqt status                 # 평가금액·보유·손익 요약

# 데이터
uv run tqt data sync              # 시세 수집/갱신
uv run tqt data status            # 보유 데이터 현황

# 백테스트
uv run tqt backtest run --sleeve kr-global-etf --all
uv run tqt backtest walkforward --strategy faber
uv run tqt backtest sweep --param sma_days --values 100,150,200,250,300
uv run tqt backtest plan

# 페이퍼 · 실행
uv run tqt paper reset --cash 1000000
uv run tqt cycle --force          # 한 번만 실행 (테스트용)
uv run tqt run --dashboard        # 상시 실행
uv run tqt dashboard              # 대시보드만

# 제어
uv run tqt halt "이유"   /   uv run tqt resume
uv run tqt telegram-id --write    # 텔레그램 숫자 chat id 찾아서 .env에 저장
uv run tqt notify-test
```

> 자주 하는 실수가 `TELEGRAM_CHAT_ID` 에 봇의 `@username` 을 넣는 거예요. 텔레그램은 숫자 ID를
> 요구해서, 잘못 넣으면 모든 알림이 "chat not found" 로 실패하고 `/halt` 같은 원격
> 명령도 조용히 안 먹습니다. 봇한테 먼저 말을 걸고 `uv run tqt telegram-id --write` 를 쓰세요.

### 텔레그램 명령어

`/status` `/positions` `/report` `/orders` `/signals` `/plan` `/rebalance`
`/halt` `/resume` `/ip` `/help`

명령은 `TELEGRAM_CHAT_ID` 로 등록된 채팅에서만 동작해요(나머지는 무시합니다).

---

## 7. 라즈베리파이 배포

**Docker (64-bit 라즈베리파이 OS 권장)**

```bash
cp .env.example .env && vi .env
docker compose up -d
docker compose logs -f
docker compose exec bot tqt doctor
```

**systemd (Docker 없이)**

`deploy/tqt.service` 맨 위 주석에 설치 순서를 적어뒀어요.
`deploy/tqt-sync.timer` 는 매일 16:30 KST에 시세를 갱신합니다.

> 대시보드는 인터넷에 직접 열지 마세요. 계좌 잔고랑 킬 스위치가 그대로 노출돼요.
> 집 안 네트워크나 Tailscale/WireGuard 같은 VPN 안에서만 접근하는 걸 권합니다.

### 스케줄

| 시각(KST) | 작업 |
|---|---|
| 15:00 월~금 | 국내 리밸런싱 판단 (정규장 중, 종가 단일가 전) |
| 04:30 화~토 | 미국 리밸런싱 판단 (미국 정규장 마감 30분 전) |
| 08:00 매일 | 일일 리포트 발송 |
| 30분마다 | 공인 IP 확인 + 평가금액 기록 |

실제 리밸런싱은 월말 마지막 영업일에만 해요. 그날인지는 날짜 계산으로 정하지 않고
토스 장운영 캘린더에서 "다음 영업일이 다른 달인가"로 판단합니다. 그래서
대체공휴일(예: 2026-08-17 광복절 대체휴일)도 알아서 처리돼요.

---

## 8. 토스 Open API 제약사항 (직접 측정한 값)

이 프로젝트를 만들면서 직접 확인한 내용이에요. 설계도 이 제약에 맞춰서 했습니다.

| 항목 | 실측 |
|---|---|
| 모의투자/샌드박스 | **없음** → 페이퍼 트레이딩을 직접 구현해야 함 |
| WebSocket | **없음** → REST 폴링만 가능 |
| 캔들 간격 | `1d`, `1m` **뿐** |
| 일봉 히스토리 | 2010년까지 (16년 이상) — 백테스트 충분 |
| **1분봉 히스토리** | **약 4일치뿐** → **인트라데이 백테스트 불가** |
| 캔들 페이지 | 1회 최대 200봉, **최신순** 정렬, `nextBefore` 커서 |
| 액세스 토큰 | 24시간 (`expires_in=86399`) |
| 허용 IP | 필수. 미등록 IP는 403 `edge-blocked` |
| 계좌 종류 | 종합매매(BROKERAGE)만. **연금계좌 자동매매 불가** |
| 숫자 표현 | 전부 문자열 → `Decimal` 사용 필수 (이 코드는 float를 쓰지 않습니다) |
| Rate limit | 그룹별 초당 제한. `ACCOUNT` 1회/초가 가장 타이트 |

제일 컸던 건 1분봉이 4일치뿐이라는 점이에요. 단기·데이트레이딩 전략은 이 API로는
백테스트 자체를 할 수가 없습니다. 저빈도 일봉 전략을 고른 것도 취향이라기보다는 이 제약 때문이에요.

---

## 9. 구조

```
src/tqt/
├── config.py            설정 (live 모드는 이중 확인 필요)
├── universe.py          거래 유니버스 (API로 전 종목 검증 완료)
├── portfolio.py         멀티 전략 배분
├── risk.py              리스크 한도 · 킬 스위치
├── runner.py            트레이딩 루프 · 스케줄러 · 텔레그램 명령
├── ops.py               장운영 캘린더 · IP 감시 · 사전점검
├── tick.py              KRX 호가단위
├── cli.py               tqt 명령
├── toss/                API 클라이언트 (인증·레이트리밋·재시도·에러·모델)
├── data/                SQLite 저장소 · 시세 수집
├── strategy/            전략 (논문 기반)
├── backtest/            엔진 · 비용모델 · 지표 · walk-forward
├── execution/           브로커 (paper / live)
├── notify/              텔레그램 · 디스코드
└── web/                 FastAPI 대시보드
```

설계에서 신경 쓴 점은 두 가지예요.

- 전략은 목표 비중만 돌려줘요. 주문 만들기, 현금 관리, 리스크 검사는 따로 떨어진 계층입니다.
  그래서 **똑같은 전략 객체가 백테스트·페이퍼·실거래를 모두 돌려요.**
  페이퍼랑 실거래가 서로 다른 코드를 쓰면 페이퍼 단계를 하는 의미가 없어지니까요.
- 백테스트는 종가에 판단하고 다음날 시가에 체결합니다. 전략에 넘기는 데이터프레임을 판단일까지
  잘라서 주기 때문에 미래 데이터를 볼 수가 없어요.
  룩어헤드 편향을 조심해서 피하는 게 아니라 **구조적으로 생길 수가 없게** 해뒀습니다
  (테스트로 검증: `tests/test_engine.py`).

```bash
uv run pytest              # 113개 테스트
uv run ruff check src/ tests/
```

---

## 참고 문헌

전략은 전부 아래 문헌의 규칙을 그대로 구현한 거예요.

- **Gary Antonacci**, *Dual Momentum Investing* (2014). 상대 + 절대 모멘텀.
  2008년식 폭락에서 살아남게 해주는 게 절대 모멘텀 필터예요.
- **Mebane Faber**, *A Quantitative Approach to Tactical Asset Allocation* (2007).
  10개월 이동평균 추세 필터. 아웃오브샘플에서 제일 잘 버틴 단순 규칙입니다.
- **Wouter Keller & Jan Willem Keuning**, *Vigilant Asset Allocation* (2017).
  13612W 모멘텀과 breadth 방어. 유니버스 크기에 따라 B값을 조정해야 해요.
- **Ernest Chan**, *Quantitative Trading*. 백테스트 함정(룩어헤드·생존편향·데이터스누핑).
- **David Bailey & Marcos López de Prado**, *The Deflated Sharpe Ratio* (2014).
  파라미터를 여러 개 시험했을 때의 Sharpe 보정. `uv run tqt backtest sweep` 의 `DeflSharpe`.
- **Andreas Clenow**, *Stocks on the Move* (2015). 변동성 기반 포지션 사이징.
- **Robert Carver**, *Systematic Trading*. 리스크 목표 기반 설계, 과최적화 회피.

---

## 실거래 체크리스트

실거래 전에 전부 확인하세요.

- [ ] `uv run tqt doctor` 전 항목 OK (특히 허용 IP, 알림 채널)
- [ ] 페이퍼 트레이딩 **1개월 이상** 무중단 + 리밸런싱 1회 이상 정상 수행
- [ ] walk-forward OOS 최대낙폭을 실제로 감당할 수 있는지 확인
      (100만원이면 -15% = -15만원. 1,000만원이면 -150만원.)
- [ ] `config/portfolio.toml` 배분 확인
- [ ] `TQT_MAX_DAILY_LOSS_PCT`, `TQT_MAX_POSITION_WEIGHT` 값 확인
- [ ] 텔레그램 `/halt` 를 **실제로 눌러보고** 정지되는지 확인
- [ ] 계좌에 입금 (현재 예수금 0원 → 주문이 `insufficient-buying-power` 로 거부됩니다)
- [ ] 잃어도 생활에 지장 없는 금액으로 시작
- [ ] `.env` 가 커밋되지 않았는지 확인: `git check-ignore -v .env`

---

## 면책

투자 조언이 아닙니다. 이 소프트웨어는 실제 자금으로 주문을 넣고,
손실은 전부 사용자 책임이에요. 백테스트 성과가 미래 수익을 보장하지는 않습니다.
버그, API 장애, 네트워크 문제, 시장 급변 때문에 예상과 다르게 동작할 수도 있어요.
**꼭 소액으로 시작하고, 감당할 수 있는 금액만 넣으세요.**

MIT License.
