# Meowgnificent · ElevenLabs 전체 음악·효과음 제작 의뢰서

2026-12-08 · 게임의 실제 21구역·음악 설정·18개 효과음 호출 키·22개 특수기를 대조한 제작 목록.

**제작 요청 142개: BGM 18곡, 효과음 120종, 선택 환경 루프 4종.** 변주를 모두 만들면 별도 파일 수는 늘어난다. 이는 이미 연결된 음원 수가 아니라 전체 교체·보강 제작안이다. P0는 현재 동작 교체와 핵심 구역, P1은 세분화·성장 기능, P2는 선택 환경음·대화 점음·보류 중인 별도 슈팅곡이다.

## 원하는 소리

따뜻한 동화책 그림 속, 통통한 견습 고양이가 사고를 수습하며 싸우는 게임이다. 작은 악단의 목관·피치카토·말렛·손 타악기로 짧고 기억나는 선율과 통통 튀는 박자를 만든다. 살짝 서툰 인간적인 연주와 짧은 코믹한 응답을 살린다. 고급 라운지·낭만적 피아노·거대한 영화음악의 비중을 낮춘다. 보스는 박자와 저음의 무게를 키우되 동일한 작은 악단의 음색을 유지한다.

곡을 만들 때 메인 메뉴를 먼저 2~3안 생성해 공통 악기·공간감의 기준으로 고른다. 이어 1장→상점→첫 보스 순서로 비교한 뒤 나머지를 제작한다. 서로 다른 프롬프트만으로 동일 선율 재현을 보장할 수 없으므로 연결감은 결과를 듣고 선별한다.

## 사용 방법

1. BGM은 ElevenLabs의 음악 생성 기능, 효과음·짧은 지글은 음향 생성 기능에서 제작한다. 아래 영문 프롬프트는 각 항목만 복사해도 완결되도록 공통 스타일을 이미 포함했다.
2. `ELEVENLABS-BATCH.jsonl`은 같은 목록의 기계 판독 데이터다. 각 줄에 프롬프트·목표 길이·루프·변주 수·파일명·우선순위가 있다. ElevenLabs API의 직접 요청 스키마가 아니며 사용 중인 UI·자동화 도구에 맞춰 필드를 매핑한다. 한 프롬프트에 전체 음원을 동시에 생성하도록 요구하지 않는다.
3. `ELEVENLABS-ALL-PROMPTS.txt`는 동일 내용을 한 번에 전달하는 텍스트 묶음이다. 외주·작업 에이전트에 이 파일과 의뢰서를 함께 전달한다.
4. 생성 UI가 목표보다 긴 최소 길이를 요구하면 지원하는 길이로 만든 뒤 필요한 공격·감쇠 구간을 잘라 쓴다. 아래 목표 길이는 게임 적용 편집 기준이며 제품의 지원 범위를 단정하는 값이 아니다.

## 납품·루프·믹스

- 원본은 가능하면 48kHz·24bit WAV, BGM 스테레오·효과음 모노로 보관한다. 원본을 게임 패키지에 모두 넣지 않는다. 반복 효과음은 `id_v01.wav`처럼 각각 별도 파일로 납품하며 긴 파일에 여러 소리를 묶지 않는다.
- BGM은 첫 박자부터 사용할 수 있는 일정한 반복 구간으로 만든다. 시작·끝 페이드와 긴 도입·마무리를 피한다. AI가 만든 루프는 편집 후 연결 지점을 직접 듣고 클릭·박자 어긋남을 확인한다.
- 게임용 배경음악은 현재 파이프라인 기준 44.1kHz Ogg Vorbis, 통합 -25 LUFS·true peak -2dBFS 이하에서 시작해 실제 전투와 비교한다. 조용한 게임 내 믹스와 악기 편성의 고급스러움은 별도 문제다. 모든 효과음을 같은 LUFS로 강제하지 않는다.
- 효과음은 첫 20~30ms 안에 행동을 알아볼 수 있는 어택, 짧은 감쇠, 10~20ms 경계 페이드가 기준이다. 잦은 발사·명중·발걸음은 변주를 교대하고 동시에 모두 겹치지 않는다. 휴대폰에서 저음 없이도 읽혀야 한다.
- 위험 예고·플레이어 피격·수습 성공을 보상·타격 장식보다 우선한다. 현재 효과음 동시 재생 한도는 8개다. 배경음악·환경 루프는 별도 재생층으로 관리할 대상이다.
- 빔·도장·급강하는 예고 시작과 실제 판정 시작을 각각 별도 소리에 정렬한다. 길이 자체로 판정을 바꾸지 않는다. 메테오 한 발을 여러 번 재생할 때 음량을 낮추고 각 타격에 긴 폭발음을 붙이지 않는다.
- 추가 BGM은 96~128초 반복 중심으로 편집하고 환경음은 필요한 구역에서 하나씩 쓴다. 생성 WAV 전체를 배포하는 대신 게임용 변환본의 용량을 측정한다. 현재 약 31.7MB 음악 팩을 참고해 교체 후 예산을 다시 산출한다.

## 현재 연결과 교체 범위

현재 `data/music.json`에 물리 음원 13개, `sound_palette.gd`에 호출 키 18개가 있다. `cast_arcane`은 현재 물 소리를 공유하므로 비전 전용음을 별도로 제안한다. `classroom`·`shop`·`garden`은 공통/구형 fallback 슬롯이다. 새 곡을 중복 제작하지 않고 각각 1장·핍 상점·정원 곡으로 매핑한다. 나머지 새 ID는 아직 코드에 연결하지 않은 제작 제안이며, 생성 후 이벤트 매핑·음량·타이밍 연결이 필요하다.

| 게임 구역 | 제작할 BGM ID |
| --- | --- |
| 타이틀·성장/출발 수첩 | bgm_01_main_menu |
| 오프닝 | bgm_02_prologue |
| 1-1·1-2·1-3 | bgm_03_stage_01_detention |
| 1장 거대 빗자루 | bgm_11_boss_broom |
| 2-1·2-2 | bgm_04_stage_02_library |
| 2-3 낙제 마법사 | bgm_05_stage_05_failed_wizards |
| 반납 장부 강적 조우 | bgm_12_midboss_folio_warden |
| 2장 도장 사서 | bgm_13_boss_stamp |
| 3-1·3-2 | bgm_06_stage_03_garden |
| 3-3 반듯한 정원 | bgm_07_stage_06_ordered_promenade |
| 3장 정원사 | bgm_14_boss_topiary |
| 4-1·4-2·4-3 | bgm_08_stage_07_harbour |
| 4장 갈매기 | bgm_15_boss_gull |
| 앞 세 핍 상점 | bgm_09_stage_04_pip_shop |
| 마지막 핍 쉼터 | bgm_10_last_rest |
| 본편 최종 마도서 | bgm_16_boss |
| 엔딩 | bgm_17_ending |
| 별도 마도서 슈팅 실험 | bgm_18_grimoire_scroll_prototype (P2) |

구역 21개를 각각 다른 곡으로 만들 필요는 없다. 장의 같은 장소는 선율을 공유하며 상점과 보스에서 분위기를 전환한다. 성장 2~4단계의 추가 후보·연구·숙련·해금 소리는 아래 개별 항목에 포함했다. 대사 전체 성우 녹음은 이번 음악·효과음 목록의 대상이 아니며 선택 제작하는 짧은 비언어 점음만 포함한다.

## 전체 작업표

| ID | 구분 | 용도 | 목표 초 | 루프 | 변주 | 우선순위 |
| --- | --- | --- | ---: | --- | ---: | --- |
| bgm_01_main_menu | music | 메인 메뉴·출발 준비 | 96 | 예 | 1 | P0 |
| bgm_02_prologue | music | 첫 시나리오·말썽의 시작 | 96 | 예 | 1 | P0 |
| bgm_03_stage_01_detention | music | 1장·창고와 복도 | 120 | 예 | 1 | P0 |
| bgm_04_stage_02_library | music | 2장·도서관과 서가 | 120 | 예 | 1 | P0 |
| bgm_05_stage_05_failed_wizards | music | 2-3·낙제 마법사들 | 112 | 예 | 1 | P1 |
| bgm_06_stage_03_garden | music | 3장·정원과 수로 | 120 | 예 | 1 | P0 |
| bgm_07_stage_06_ordered_promenade | music | 3-3·너무 반듯한 정원 | 112 | 예 | 1 | P1 |
| bgm_08_stage_07_harbour | music | 4장·절벽과 항구 | 120 | 예 | 1 | P0 |
| bgm_09_stage_04_pip_shop | music | 핍 상점·잠깐 쉬는 수다 | 104 | 예 | 1 | P0 |
| bgm_10_last_rest | music | 최종전 직전·마지막 쉼터 | 96 | 예 | 1 | P1 |
| bgm_11_boss_broom | music | 1장 보스·거대 빗자루 | 112 | 예 | 1 | P0 |
| bgm_12_midboss_folio_warden | music | 중간 강적·반납 장부 | 112 | 예 | 1 | P1 |
| bgm_13_boss_stamp | music | 2장 보스·도장 사서 | 112 | 예 | 1 | P0 |
| bgm_14_boss_topiary | music | 3장 보스·정원사 | 112 | 예 | 1 | P0 |
| bgm_15_boss_gull | music | 4장 보스·거대 갈매기 | 112 | 예 | 1 | P0 |
| bgm_16_boss | music | 최종 보스·살아 있는 마도서 | 128 | 예 | 1 | P0 |
| bgm_17_ending | music | 엔딩·어쩌다 보니 대단한 마법사 | 100 | 예 | 1 | P1 |
| bgm_18_grimoire_scroll_prototype | music | 별도 마도서 슈팅 실험용 | 120 | 예 | 1 | P2 |
| cast_fire | sfx | 불 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_water | sfx | 물 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_arcane | sfx | 비전 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_ice | sfx | 얼음 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_wind | sfx | 바람 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_stone | sfx | 돌 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_leaf | sfx | 풀 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_lightning | sfx | 번개 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| cast_metal | sfx | 금속 기본 주문 발사 | 0.35 | 아니오 | 3 | P0 |
| miscast | sfx | 마법 실패 | 0.5 | 아니오 | 3 | P0 |
| skill | sfx | 특수기 공통 발동 | 0.6 | 아니오 | 3 | P0 |
| hit | sfx | 적 명중 | 0.2 | 아니오 | 4 | P0 |
| hurt | sfx | 플레이어 피격 | 0.35 | 아니오 | 3 | P0 |
| pickup | sfx | 재화 획득 | 0.22 | 아니오 | 4 | P0 |
| gear | sfx | 장비 발견 | 0.65 | 아니오 | 3 | P0 |
| equip | sfx | 장비 착용 | 0.4 | 아니오 | 3 | P0 |
| clear | sfx | 구역 완료 | 1.6 | 아니오 | 3 | P0 |
| ui_tap | sfx | 버튼 누름 | 0.12 | 아니오 | 4 | P0 |
| foot_wood | sfx | 나무 바닥 발걸음 | 0.18 | 아니오 | 5 | P1 |
| foot_stone | sfx | 돌 바닥 발걸음 | 0.18 | 아니오 | 5 | P1 |
| foot_dirt | sfx | 흙길 발걸음 | 0.2 | 아니오 | 5 | P1 |
| roll_start | sfx | 구르기 시작 | 0.3 | 아니오 | 3 | P1 |
| roll_land | sfx | 구르기 착지 | 0.25 | 아니오 | 3 | P1 |
| wall_bump | sfx | 벽에 부딪힘 | 0.3 | 아니오 | 3 | P1 |
| spell_overreaction | sfx | 폭주 발사 | 0.65 | 아니오 | 3 | P1 |
| spell_recover | sfx | 실수탄 수습 성공 | 0.4 | 아니오 | 3 | P1 |
| spell_redirect | sfx | 수습탄 반격 | 0.45 | 아니오 | 3 | P1 |
| spell_cancel | sfx | 주문 준비 취소 | 0.25 | 아니오 | 2 | P1 |
| stone_charge_loop | sfx | 돌 주문 충전 루프 | 1.5 | 예 | 1 | P1 |
| shield_break | sfx | 방어막 소진 | 0.4 | 아니오 | 3 | P1 |
| heal | sfx | 체력 회복 | 0.55 | 아니오 | 3 | P1 |
| enemy_defeat | sfx | 일반 몹 해제 | 0.45 | 아니오 | 4 | P1 |
| enemy_spawn | sfx | 적 출현 | 0.45 | 아니오 | 3 | P1 |
| enemy_projectile | sfx | 적 탄 발사 | 0.3 | 아니오 | 4 | P1 |
| enemy_windup | sfx | 일반 적 공격 예고 | 0.4 | 아니오 | 3 | P1 |
| ui_confirm | sfx | 중요 선택 확인 | 0.22 | 아니오 | 3 | P1 |
| ui_back | sfx | 닫기·뒤로 | 0.18 | 아니오 | 3 | P1 |
| ui_invalid | sfx | 조건 부족 | 0.25 | 아니오 | 2 | P1 |
| notebook_page | sfx | 수첩 페이지 | 0.35 | 아니오 | 3 | P1 |
| goal_pin | sfx | 성장 목표 지정 | 0.35 | 아니오 | 2 | P1 |
| goal_complete | sfx | 성장 목표 달성 | 1.2 | 아니오 | 2 | P1 |
| goal_offer | sfx | 확정 목표 후보 등장 | 0.75 | 아니오 | 2 | P1 |
| reward_reveal | sfx | 장비 보상 제시 | 0.75 | 아니오 | 3 | P1 |
| wand_level | sfx | 지팡이 +단계 강화 | 0.85 | 아니오 | 3 | P1 |
| wand_grade | sfx | 지팡이 등급 승급 | 1.8 | 아니오 | 2 | P1 |
| gear_mend | sfx | 수선·강화 작업 | 0.8 | 아니오 | 3 | P1 |
| gear_evolve | sfx | 속성 진화 완성 | 2.2 | 아니오 | 2 | P1 |
| pair_complete | sfx | 조합·세트 완성 | 1.1 | 아니오 | 2 | P1 |
| research_buy | sfx | 영구 연구 구매 | 0.9 | 아니오 | 3 | P1 |
| trait_select | sfx | 출발 특성 선택 | 0.7 | 아니오 | 2 | P1 |
| trait_trigger | sfx | 선택 특성 발동 | 0.28 | 아니오 | 3 | P1 |
| mastery_progress | sfx | 숙련 기록 갱신 | 0.5 | 아니오 | 3 | P1 |
| permanent_unlock | sfx | 영구 선택지 해금 | 2.3 | 아니오 | 2 | P1 |
| coin_buy | sfx | 크라운 구매 | 0.45 | 아니오 | 3 | P1 |
| coin_sell | sfx | 장비 판매 | 0.4 | 아니오 | 3 | P1 |
| starlight_pickup | sfx | 별빛 획득 | 0.35 | 아니오 | 4 | P1 |
| pip_unlock_ready | sfx | 핍 상위 구매 조건 충족 | 1.3 | 아니오 | 2 | P1 |
| gate_charge | sfx | 게이트 생성 | 1.3 | 아니오 | 2 | P1 |
| gate_enter | sfx | 다음 구역 진입 | 0.9 | 아니오 | 3 | P1 |
| rest_save | sfx | 찻잔 저장 | 1.0 | 아니오 | 2 | P1 |
| parcel_deliver | sfx | 핍 주문 배달 | 1.0 | 아니오 | 2 | P1 |
| pot_break | sfx | 화분·깨지는 소품 | 0.6 | 아니오 | 4 | P1 |
| crate_break | sfx | 상자 파괴 | 0.6 | 아니오 | 4 | P1 |
| water_extinguish | sfx | 불 끄기 | 0.65 | 아니오 | 3 | P1 |
| boss_reveal | sfx | 보스 등장 신호 | 1.6 | 아니오 | 2 | P1 |
| boss_down | sfx | 장 보스 해제 | 2.8 | 아니오 | 2 | P1 |
| result_defeat | sfx | 패배 결과 | 3.0 | 아니오 | 1 | P1 |
| result_victory | sfx | 최종 승리 | 5.0 | 아니오 | 1 | P1 |
| impact_fire | sfx | 불 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_water | sfx | 물 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_arcane | sfx | 비전 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_ice | sfx | 얼음 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_wind | sfx | 바람 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_stone | sfx | 돌 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_leaf | sfx | 풀 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_lightning | sfx | 번개 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| impact_metal | sfx | 금속 속성 명중 | 0.4 | 아니오 | 3 | P1 |
| skill_spark_burst | sfx | Pocket Spark 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_ember_ring | sfx | Hearth Circle 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_cinder_fan | sfx | Cinder Fan 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_margin_burst | sfx | Runaway Footnotes 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_frost_wave | sfx | Frosty Whiskers 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_blink_burst | sfx | Hop, Then Pop 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_chicken_dash | sfx | Definitely a Dragon 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_pip_eagle | sfx | Please Be a Dragon This Time 전용 특수기 | 2.0 | 아니오 | 2 | P1 |
| skill_vine_snare | sfx | Overgrown Greetings 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_potion_bomb | sfx | Bloop's Best Batch 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_thunder_stamp | sfx | Three Rumbles 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_bubble_guard | sfx | One More Sip 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_comet_shower | sfx | Doodles from Above 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_meteor_shower | sfx | Warm Meteor Shower 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_chain_lightning | sfx | Dancing Lightning 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_tidal_surge | sfx | Teacup Tide 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_frost_nova | sfx | Snowflake Surprise 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_cyclone | sfx | Whisker Whirlwind 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_stone_quake | sfx | Sleepy Mountain 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_verdant_grove | sfx | Overgrown Tea Garden 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_metal_bloom | sfx | Silverthorn Blossom 전용 특수기 | 1.2 | 아니오 | 2 | P1 |
| skill_wind_dragon | sfx | It's a Real Dragon! 전용 특수기 | 2.0 | 아니오 | 2 | P1 |
| broom_sweep | sfx | 거대 빗자루 쓸기 | 0.8 | 아니오 | 2 | P1 |
| broom_stomp | sfx | 거대 빗자루 찍기 | 0.8 | 아니오 | 2 | P1 |
| stamp_windup | sfx | 사서 도장 예고 | 0.8 | 아니오 | 2 | P1 |
| stamp_impact | sfx | 사서 도장 찍기 | 0.8 | 아니오 | 2 | P1 |
| paper_barrage | sfx | 책장 탄막 | 0.8 | 아니오 | 2 | P1 |
| topiary_snip | sfx | 정원사 가지치기 | 0.8 | 아니오 | 2 | P1 |
| vine_warning | sfx | 덩굴 지면 예고 | 0.8 | 아니오 | 2 | P1 |
| seed_shot | sfx | 씨앗 발사 | 0.8 | 아니오 | 2 | P1 |
| gull_dive | sfx | 갈매기 급강하 | 0.8 | 아니오 | 2 | P1 |
| gull_gust | sfx | 갈매기 돌풍 | 0.8 | 아니오 | 2 | P1 |
| gull_call | sfx | 갈매기 보스 울음 | 0.8 | 아니오 | 2 | P1 |
| grimoire_wake | sfx | 마도서 각성 | 1.8 | 아니오 | 2 | P1 |
| grimoire_page_turn | sfx | 마도서 책장 넘김 | 0.8 | 아니오 | 2 | P1 |
| beam_charge | sfx | 빔 예고 | 0.8 | 아니오 | 2 | P1 |
| beam_release | sfx | 빔 발사 | 0.8 | 아니오 | 2 | P1 |
| hazard_activate | sfx | 바닥 장판 활성 | 0.8 | 아니오 | 2 | P1 |
| spellbook_seal | sfx | 마도서 봉인·해제 | 1.8 | 아니오 | 2 | P1 |
| voice_cat | sfx | 먀말레이드 대화 점음 | 0.25 | 아니오 | 4 | P2 |
| voice_teacher | sfx | 꾹장님 대화 점음 | 0.25 | 아니오 | 4 | P2 |
| voice_pip | sfx | 핍 대화 점음 | 0.25 | 아니오 | 4 | P2 |
| voice_book | sfx | 마도서 대화 점음 | 0.25 | 아니오 | 4 | P2 |
| amb_library | ambience | 도서관 작은 공기 | 12 | 예 | 1 | P2 |
| amb_garden | ambience | 정원 바람 | 12 | 예 | 1 | P2 |
| amb_water | ambience | 정원 수로 | 12 | 예 | 1 | P2 |
| amb_harbour | ambience | 항구 바다 | 12 | 예 | 1 | P2 |

## 개별 생성 프롬프트

### bgm_01_main_menu — 메인 메뉴·출발 준비

music · 96초 목표 · loop · 1변주 · P0

게임 내 용도: 타이틀·출발 특성 선택. 기존 main_menu 교체

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 96 BPM, G major. A cheeky three-note clarinet question answered by thumb piano and pizzicato strings; a soft brushed march that feels curious and inviting. A tiny magical adventure is about to begin. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_02_prologue — 첫 시나리오·말썽의 시작

music · 96초 목표 · loop · 1변주 · P0

게임 내 용도: 오프닝 대사와 꾹장님·마력 주입 장면. prologue

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 84 BPM, lightly bouncing 6/8. Curious bassoon, little plucks, sparse wooden clicks and a small celesta sparkle. Comic suspense around a forbidden book on a classroom desk, followed by the dignified teacher catching a tiny catastrophe. Stay beneath dialogue. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_03_stage_01_detention — 1장·창고와 복도

music · 120초 목표 · loop · 1변주 · P0

게임 내 용도: 1-1·1-2·1-3. stage_01_detention

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 110 BPM, C major with mischievous chromatic turns. Busy little clarinet, muted guitar plucks, warm bassoon and hollow wooden taps. An apprentice sneaks around crates, shelves and living dust. Light footstep-like groove and a memorable two-bar hook. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_04_stage_02_library — 2장·도서관과 서가

music · 120초 목표 · loop · 1변주 · P0

게임 내 용도: 2-1·2-2. stage_02_library

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 112 BPM, E minor with a playful Dorian lift. Staccato bass clarinet, muted string plucks, soft book-tap percussion and little marimba answers. Whispering books become a slightly unruly puzzle; alert and nimble, never solemn. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_05_stage_05_failed_wizards — 2-3·낙제 마법사들

music · 112초 목표 · loop · 1변주 · P1

게임 내 용도: 2-3. stage_05_failed_wizards

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 118 BPM, A Dorian. A comic call-and-response between a squeaky wooden flute and a low bassoon, lopsided offbeat plucks, hand percussion and tiny wrong-note surprises. A friendly chaotic magical scuffle with a strong readable pulse. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_06_stage_03_garden — 3장·정원과 수로

music · 120초 목표 · loop · 1변주 · P0

게임 내 용도: 3-1·3-2. stage_03_garden

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 116 BPM, D major. Breezy recorder, rounded marimba, dry plucked strings and gentle frame drum. Floral, sunny and curious, with a springy action groove and occasional little watery bell drops. Keep the melody simple enough to remember after one loop. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_07_stage_06_ordered_promenade — 3-3·너무 반듯한 정원

music · 112초 목표 · loop · 1변주 · P1

게임 내 용도: 3-3. stage_06_ordered_promenade

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 122 BPM, F major. An amusingly over-organized toy march: precise woodblocks, clipped bassoon, pizzicato ostinato and little flute interruptions that gently disrupt the symmetry. Playful pressure, clever little rhythmic hiccups, clear four-beat footing. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_08_stage_07_harbour — 4장·절벽과 항구

music · 120초 목표 · loop · 1변주 · P0

게임 내 용도: 4-1·4-2·4-3에 새 전용곡. 현재 공통 classroom을 사용하는 구간

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 124 BPM, D Mixolydian. Small squeezebox, wooden flute, plucked low strings and hand drum, with a buoyant rolling rhythm like a small seaside escapade. Windy and adventurous rather than a grand pirate spectacle. A compact hook survives busy combat. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_09_stage_04_pip_shop — 핍 상점·잠깐 쉬는 수다

music · 104초 목표 · loop · 1변주 · P0

게임 내 용도: 핍 창고·도서관·피크닉 상점. stage_04_pip_shop

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 92 BPM, F major. A friendly squirrel merchant's jaunty miniature tune with ukulele-like plucks, soft clarinet, warm rounded bass and sparse shaker. Familiar, comfortable and faintly cheeky; leave long gaps for little purchase sounds. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_10_last_rest — 최종전 직전·마지막 쉼터

music · 96초 목표 · loop · 1변주 · P1

게임 내 용도: 마지막 핍 쉼터 last_loose_end 전용 제안

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 80 BPM, G major with a small E-minor shadow. A softer version of a cozy shop ensemble: quiet clarinet, sparse thumb piano, plucked strings and a restrained pulse. Courage before an important test, with a little reassuring comic warmth. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_11_boss_broom — 1장 보스·거대 빗자루

music · 112초 목표 · loop · 1변주 · P0

게임 내 용도: broom_closet. 현재 공통 boss곡 분리

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 142 BPM, C minor with comic major answers. Bounding bassoon ostinato, brisk wooden brush percussion, plucked low strings and brief flute squeaks. A huge clumsy broom stomps, winds up and sweeps. Big readable beats, funny physical weight, energetic small ensemble. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_12_midboss_folio_warden — 중간 강적·반납 장부

music · 112초 목표 · loop · 1변주 · P1

게임 내 용도: Folio Warden 조우. midboss_folio_warden

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 134 BPM, E Dorian. Ticking woodblocks, nimble low clarinet, sharp short plucks and a repeating three-note question. A fussy magical book insists on an overdue return; brisk chase energy and amusingly officious authority. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_13_boss_stamp — 2장 보스·도장 사서

music · 112초 목표 · loop · 1변주 · P0

게임 내 용도: librarian_office. 기존 midboss_folio_warden 공유를 분리하는 제안

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 138 BPM, A minor. An officious miniature march with a satisfying stomp-and-rest rhythm, clipped bassoon, pizzicato strings and paper-dry snare brushes. Magical forms and giant stamps create hectic comic bureaucracy. Leave gaps around each strong beat for attack tells. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_14_boss_topiary — 3장 보스·정원사

music · 112초 목표 · loop · 1변주 · P0

게임 내 용도: maze_heart. 현재 공통 boss곡 분리

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 144 BPM, D Dorian. Quick dry plucks, wooden clicks, breathy flute fragments and a rolling hand-drum groove. Hedges are trimmed with absurd determination while vines chase a little cat. Nimble, leafy, funny and increasingly insistent. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_15_boss_gull — 4장 보스·거대 갈매기

music · 112초 목표 · loop · 1변주 · P0

게임 내 용도: lighthouse_top. 현재 공통 boss곡 분리

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 148 BPM, D Mixolydian. Leaping wooden flute, short squeezebox chords, plucked bass and brisk frame-drum accents. Comic aerial swoops and a pushy seaside bird; a strong backbeat supports dodging. Bright danger and physical swagger without an orchestral climax. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_16_boss — 최종 보스·살아 있는 마도서

music · 128초 목표 · loop · 1변주 · P0

게임 내 용도: 본편 grand_archive 최종전. boss 교체

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 150 BPM, E minor with playful chromatic magic. A larger-feeling but still intimate storybook ensemble: low plucked strings, contrabass clarinet, dark wooden percussion, bright celesta symbols and a memorable crooked melody. A living rectangular spellbook commands flying pages. Serious rhythmic stakes, mischievous personality, clear space for bullet and beam warnings. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_17_ending — 엔딩·어쩌다 보니 대단한 마법사

music · 100초 목표 · loop · 1변주 · P1

게임 내 용도: 엔딩 컷신·긴 클리어 결과 체류용 제안

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 94 BPM, G major. The cozy small-band main-theme spirit returns in a modest happy dance with clarinet, marimba, warm plucks and soft hand percussion. Earned relief, a tiny proud swagger and one affectionate comic wink. Human-scale celebration, warm and hummable. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### bgm_18_grimoire_scroll_prototype — 별도 마도서 슈팅 실험용

music · 120초 목표 · loop · 1변주 · P2

게임 내 용도: 별도 마도서 슈팅 검토본용. 보류 중인 전투 개발과 분리한 선택 제작

```text
Instrumental soundtrack for Meowgnificent, a cozy storybook action roguelite about a round orange apprentice cat whose spells go amusingly wrong. A small, characterful acoustic toy-band: warm woodwinds, slightly imperfect plucked strings, wooden percussion, occasional celesta and soft hand-played bass. A hummable short motif, springy rhythm, handmade warmth and light comic timing. Clear musical space for frequent spell and hit effects. No vocals or spoken words, no sweeping romantic piano, symphonic grandeur, epic choir, glossy lounge jazz, trailer rises, aggressive EDM drops or harsh chiptune leads. 156 BPM, E Dorian. A tightly propulsive wooden-percussion groove, punchy plucked bass, small clarinet hooks, hand-played marimba and restrained shimmering magic. Continuous forward danger with readable rhythmic breathing spaces. A walking cat faces living pages and sweeping magic. Maintain the same handmade storybook band identity. Maintain an even groove; make the last bar naturally reconnect to the first. No intro, outro, fade-in or fade-out. Deliver a loop-friendly complete section.
```

### cast_fire — 불 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_fire

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A compact soft fireball release: a warm breathy fwoop with a tiny crackling spark, rounded and quick. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_water — 물 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_water

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small pressurized water spell release: a rounded liquid bloop and a quick clean splash flick, fresh and springy. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_arcane — 비전 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_arcane

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little neutral magic puff: a hollow wooden pop layered with one soft glassy sparkle, neither watery nor electrical. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_ice — 얼음 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_ice

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short frosty spell release: a tiny dry crystal chink with a soft icy breath, crisp without sharp treble. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_wind — 바람 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_wind

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A nimble curved air spell release: one short airy whistle-swish with a soft cloth-like edge. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_stone — 돌 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_stone

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small heavy stone spell release: a rounded wooden clunk, brief gritty scrape and compact low whoosh, weighty but not boomy. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_leaf — 풀 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_leaf

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A leafy magic release: a soft elastic twig twang with a quick green leaf flutter and a rounded magical pop. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_lightning — 번개 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_lightning

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny playful electrical spell release: one quick springy bzzt with a short bright snap, tame high frequencies. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### cast_metal — 금속 기본 주문 발사

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 기본 주문 발사. 현재 cast_metal

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A silver magic release: a muted little metallic ting followed by a smooth short slice of air, light and precise. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### miscast — 마법 실패

sfx · 0.5초 목표 · one-shot · 3변주 · P0

게임 내 용도: 마법 실패·실수탄 생성

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. An amusing small magic fizzle: an uneven sputter, a tiny cork-like pop and a puff that collapses, with no explosion. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill — 특수기 공통 발동

sfx · 0.6초 목표 · one-shot · 3변주 · P0

게임 내 용도: 현재 모든 특수기 공통 발동. 세부 특수기 소리와 중첩 시 하나만 재생

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A confident paw-sized magical flourish: a short warm rising air gesture ending in a rounded bright magical release. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### hit — 적 명중

sfx · 0.2초 목표 · one-shot · 4변주 · P0

게임 내 용도: 반복 적 명중. 잦은 연타용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A compact padded magical thwack with a tiny woody tick, satisfying and readable, no metallic ring and no vocal reaction. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### hurt — 플레이어 피격

sfx · 0.35초 목표 · one-shot · 3변주 · P0

게임 내 용도: 먀말레이드 피격. 적 명중보다 우선

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft cartoon body bump and short downward wooden clonk, unmistakably a small setback, gentle but urgent, no voice. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### pickup — 재화 획득

sfx · 0.22초 목표 · one-shot · 4변주 · P0

게임 내 용도: 현재 금화·별빛 공통 획득

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One tiny warm coin tick with a short rounded high glint, light and rewarding without a full musical jingle. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gear — 장비 발견

sfx · 0.65초 목표 · one-shot · 3변주 · P0

게임 내 용도: 새 장비 획득

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft bag rustle and a small bright magical reveal twinkle, an interesting useful find rather than a huge jackpot. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### equip — 장비 착용

sfx · 0.4초 목표 · one-shot · 3변주 · P0

게임 내 용도: 장비 착용·교체

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small leather-and-wood fitting click with one neat muted magic sparkle, a deliberate satisfying equipment adjustment. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### clear — 구역 완료

sfx · 1.6초 목표 · one-shot · 3변주 · P0

게임 내 용도: 모든 적 처치 후 통로 개방

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A very short cheerful four-note wooden marimba and soft flute reward flourish, clean upward motion, modest small-adventure accomplishment. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### ui_tap — 버튼 누름

sfx · 0.12초 목표 · one-shot · 4변주 · P0

게임 내 용도: 현재 모든 버튼 공통 소리

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A single tiny padded wooden button tok with a soft papery edge, neutral, warm and suitable for hundreds of menu presses. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### foot_wood — 나무 바닥 발걸음

sfx · 0.18초 목표 · one-shot · 5변주 · P1

게임 내 용도: 창고·항구 나무 바닥

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One light padded cat paw step on old wooden floorboards, a little dry board resonance, no claws clicking. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### foot_stone — 돌 바닥 발걸음

sfx · 0.18초 목표 · one-shot · 5변주 · P1

게임 내 용도: 도서관·정원 포장길·최종방

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One soft padded cat paw step on warm stone tiles, a tiny dusty tap, no shoes or claws. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### foot_dirt — 흙길 발걸음

sfx · 0.2초 목표 · one-shot · 5변주 · P1

게임 내 용도: 정원·절벽의 실제 흙길

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One soft padded cat paw step on a sandy garden path, a small dry grit scuff, gentle and close. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### roll_start — 구르기 시작

sfx · 0.3초 목표 · one-shot · 3변주 · P1

게임 내 용도: 의도적 구르기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short rounded cloth-and-fur swish with a light body rotation, a deliberate tiny cat dodge. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### roll_land — 구르기 착지

sfx · 0.25초 목표 · one-shot · 3변주 · P1

게임 내 용도: 구르기 종료·착지

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft padded belly landing and a tiny cloth settle, endearing but physically grounded. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### wall_bump — 벽에 부딪힘

sfx · 0.3초 목표 · one-shot · 3변주 · P1

게임 내 용도: 벽 충돌

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small padded bonk against a solid wooden or stone surface, quick and comic without a voice or ringing tail. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### spell_overreaction — 폭주 발사

sfx · 0.65초 목표 · one-shot · 3변주 · P1

게임 내 용도: 기본 주문 폭주 발사

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. An unexpectedly oversized magical fwump: a tiny inhale immediately swelling into a rich rounded release with playful crackle, powerful but friendly. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### spell_recover — 실수탄 수습 성공

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 구르기로 실수탄을 잡는 순간

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A quick elastic magical catch, a clean upward rubbery glip and one crisp bright confirmation, skillful and satisfying. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### spell_redirect — 수습탄 반격

sfx · 0.45초 목표 · one-shot · 3변주 · P1

게임 내 용도: 수습한 탄의 재발사

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A caught magical blob snaps into a focused forward throw: a compact spring twang followed by a bright fast whoosh. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### spell_cancel — 주문 준비 취소

sfx · 0.25초 목표 · one-shot · 2변주 · P1

게임 내 용도: 구르기로 시전 준비 취소

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny gathering magic puff folding shut into a soft cloth fup, quiet and unobtrusive. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### stone_charge_loop — 돌 주문 충전 루프

sfx · 1.5초 목표 · loop · 1변주 · P1

게임 내 용도: 돌 계열 길게 누르기. 별도 루프 재생

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A steady close granular magical vibration with gentle stone-on-stone texture, soft rising energy implied by timbre, no pitch ramp or endpoint. Keep the texture constant and make the end reconnect naturally to the start; no obvious repeating accent or fade.
```

### shield_break — 방어막 소진

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 보호막 파괴·가드 소모

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft glassy soap-bubble shield collapses into a rounded pop and three tiny descending crystalline flecks. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### heal — 체력 회복

sfx · 0.55초 목표 · one-shot · 3변주 · P1

게임 내 용도: 회복·간식·수습 특성 회복

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A warm little liquid gulp blended with a soft upward magical shimmer, comforting and compact, no human voice. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### enemy_defeat — 일반 몹 해제

sfx · 0.45초 목표 · one-shot · 4변주 · P1

게임 내 용도: 일반 적 처치. 피격 소리와 구분

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A harmless magical creature dissolves in a soft cottony poof with a brief papery flutter and tiny loose sparkle. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### enemy_spawn — 적 출현

sfx · 0.45초 목표 · one-shot · 3변주 · P1

게임 내 용도: 봉인에서 적 등장

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small magical puff inflates with a tiny papery rattle and a soft wooden pop, quirky and readable. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### enemy_projectile — 적 탄 발사

sfx · 0.3초 목표 · one-shot · 4변주 · P1

게임 내 용도: 일반 적 발사 공통

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short mischievous spit of dusty magic: muted airy pop and a tiny dry flick, a clear contrast to the player's warm spells. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### enemy_windup — 일반 적 공격 예고

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 위험 동작 전 예고. 실제 예고 시작에 정렬

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short restrained wooden ratchet tightening once, ending just before release, clearly readable and not alarming. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### ui_confirm — 중요 선택 확인

sfx · 0.22초 목표 · one-shot · 3변주 · P1

게임 내 용도: 구매·출발 선택 확정

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Two compact warm wooden notes rising gently, a definite friendly confirmation, no long sparkle trail. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### ui_back — 닫기·뒤로

sfx · 0.18초 목표 · one-shot · 3변주 · P1

게임 내 용도: 패널 닫기·뒤로

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One soft descending wooden plop with a tiny papery fold, a gentle menu retreat. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### ui_invalid — 조건 부족

sfx · 0.25초 목표 · one-shot · 2변주 · P1

게임 내 용도: 돈·재료·공간 부족

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small muted double wooden tut, polite and clearly unsuccessful without a buzzer or harsh tone. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### notebook_page — 수첩 페이지

sfx · 0.35초 목표 · one-shot · 3변주 · P1

게임 내 용도: 성장·연구 수첩 탭 전환

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One short dry thick-paper page turn with a soft cloth binding creak, close and handmade. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### goal_pin — 성장 목표 지정

sfx · 0.35초 목표 · one-shot · 2변주 · P1

게임 내 용도: 목표 선택

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little paper tag placed down with a neat soft pin click and one warm muted bell dot. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### goal_complete — 성장 목표 달성

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 추적 목표 완성

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny cheerful three-note marimba acknowledgement with one soft magic sparkle, a meaningful personal step, not the final victory. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### goal_offer — 확정 목표 후보 등장

sfx · 0.75초 목표 · one-shot · 2변주 · P1

게임 내 용도: 2단계 목표 부품 보정 제안

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little paper card springs open with a neat wooden clack and a warm rising two-note glint. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### reward_reveal — 장비 보상 제시

sfx · 0.75초 목표 · one-shot · 3변주 · P1

게임 내 용도: 클리어·엘리트 선택 보상 열기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A cloth pouch opens with a light wooden card shuffle and a brief curious magical sparkle. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### wand_level — 지팡이 +단계 강화

sfx · 0.85초 목표 · one-shot · 3변주 · P1

게임 내 용도: 중복 장비로 +1·+2 성장

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little wooden tool resonates with two warm upward magic pulses and a satisfying final compact click. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### wand_grade — 지팡이 등급 승급

sfx · 1.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 일반 계열 다음 등급 승급

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short three-step magical transformation: gentle wood flex, a rising rounded shimmer and a confident warm chime landing, clearly bigger than a minor upgrade. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gear_mend — 수선·강화 작업

sfx · 0.8초 목표 · one-shot · 3변주 · P1

게임 내 용도: 모자 장식·목걸이 수선

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Two small wooden workshop taps and a tidy warm finishing glint, playful careful craftsmanship. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gear_evolve — 속성 진화 완성

sfx · 2.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 일반 지팡이 속성 진화. 핍 구매와 별개

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Two complementary magical textures curl together into one rounded resonant transformation bloom and settle in a short bright chime. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### pair_complete — 조합·세트 완성

sfx · 1.1초 목표 · one-shot · 2변주 · P1

게임 내 용도: 두 부위 조합·세 부위 세트 발동 준비

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Two small warm magical notes interlock, followed by a compact satisfying three-note resolution with light wooden percussion. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### research_buy — 영구 연구 구매

sfx · 0.9초 목표 · one-shot · 3변주 · P1

게임 내 용도: 별빛 연구 구매

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A quill-like scratch resolves into a small three-note wooden and glass confirmation, a clever new idea made permanent. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### trait_select — 출발 특성 선택

sfx · 0.7초 목표 · one-shot · 2변주 · P1

게임 내 용도: 3단계 출발 특성 선택

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little paper badge snaps into a notebook slot with a warm focused magical ping and a short resonant wooden tick. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### trait_trigger — 선택 특성 발동

sfx · 0.28초 목표 · one-shot · 3변주 · P1

게임 내 용도: 추가탄·수습 특성 발동 확인

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A very compact warm magic tick with a springy air flick, subtle enough to accompany repeated extra projectiles. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### mastery_progress — 숙련 기록 갱신

sfx · 0.5초 목표 · one-shot · 3변주 · P1

게임 내 용도: 4단계 숙련 진행

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft quill note and a tiny upward wooden chirp, a restrained field-research progress acknowledgement. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### permanent_unlock — 영구 선택지 해금

sfx · 2.3초 목표 · one-shot · 2변주 · P1

게임 내 용도: 새 시작 장비·특성 영구 해금

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny magical notebook opens with a flutter, then a bright memorable four-note clarinet-and-marimba reward sting; proud, warm and playful. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### coin_buy — 크라운 구매

sfx · 0.45초 목표 · one-shot · 3변주 · P1

게임 내 용도: 핍 구매·주문

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A few small warm coins settle on wood followed by one neat shop-counter click, close and satisfying. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### coin_sell — 장비 판매

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 장비 판매

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small cloth item slides across wood and two coins lightly clink together, modest and clear. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### starlight_pickup — 별빛 획득

sfx · 0.35초 목표 · one-shot · 4변주 · P1

게임 내 용도: 별빛 획득

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One small rounded glassy star plink with a soft upward shimmer, distinctly airy rather than metallic money. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### pip_unlock_ready — 핍 상위 구매 조건 충족

sfx · 1.3초 목표 · one-shot · 2변주 · P1

게임 내 용도: 핍 상위 지팡이 구매 조건 충족

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small warm feather flutter, a wooden staff tick and a friendly upward magical hint, anticipating a new shop purchase. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gate_charge — 게이트 생성

sfx · 1.3초 목표 · one-shot · 2변주 · P1

게임 내 용도: 출구 개방 전 충전

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small stone-ring gate wakes with a low rounded magical hum and a short rising paper-like shimmer, friendly and wondrous. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gate_enter — 다음 구역 진입

sfx · 0.9초 목표 · one-shot · 3변주 · P1

게임 내 용도: 게이트 통과

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A brief soft magical doorway whoosh with a warm airy fold and a tiny rounded landing pop, no long sci-fi warp. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### rest_save — 찻잔 저장

sfx · 1.0초 목표 · one-shot · 2변주 · P1

게임 내 용도: 휴식·저장 성공

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny ceramic teacup placed on a padded saucer, a short soft steam puff and a warm quiet confirmation chime. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### parcel_deliver — 핍 주문 배달

sfx · 1.0초 목표 · one-shot · 2변주 · P1

게임 내 용도: 심부름 보상

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little wrapped parcel lands softly on a wooden counter, ribbon rustles, followed by a tiny cheerful reward glint. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### pot_break — 화분·깨지는 소품

sfx · 0.6초 목표 · one-shot · 4변주 · P1

게임 내 용도: 파괴 가능한 화분

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One small terracotta pot cracks into a few soft chunky pieces with a little dry soil scatter; no glass shatter or violence. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### crate_break — 상자 파괴

sfx · 0.6초 목표 · one-shot · 4변주 · P1

게임 내 용도: 상자·나무 소품

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small light wooden crate pops apart with a dry friendly crack and a few short wooden bits landing. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### water_extinguish — 불 끄기

sfx · 0.65초 목표 · one-shot · 3변주 · P1

게임 내 용도: 물·얼음으로 불 수습

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A quick little water splash hits a small magical flame with a gentle rounded hiss and a tiny final bubble. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### boss_reveal — 보스 등장 신호

sfx · 1.6초 목표 · one-shot · 2변주 · P1

게임 내 용도: 보스 카드 등장. 전투 음악과 별도

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short low wooden double thump answered by a crooked bright magic flourish, a big odd character has arrived, playful authority. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### boss_down — 장 보스 해제

sfx · 2.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 보스 해제·작별 연출

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A heavy magical knot releases with a soft resonant fwump, fluttering sparkles and a modest happy descending-then-rising wooden melody. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### result_defeat — 패배 결과

sfx · 3.0초 목표 · one-shot · 1변주 · P1

게임 내 용도: 패배 화면 진입. 계속 반복하지 않음

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short affectionate three-note wooden-bassoon and marimba stumble, then one gently hopeful upward note. A small setback with another try waiting. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### result_victory — 최종 승리

sfx · 5.0초 목표 · one-shot · 1변주 · P1

게임 내 용도: 최종 클리어 결과 진입

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short cheerful homemade clarinet, marimba and hand-drum victory tune, a tiny apprentice is unexpectedly proud, friendly comic confidence and a clear final note. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_fire — 불 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A compact warm fire impact: rounded pof, tiny crackle and a fast dry ember tail. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_water — 물 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small focused water splash impact with a round bloop and quick droplets settling. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_arcane — 비전 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small neutral magical impact: a padded pop and a muted glassy ring fragment. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_ice — 얼음 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny icy impact with two soft crystal cracks and a brief snowy breath. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_wind — 바람 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tight airy impact with a padded swat and a quick spiraling cloth-like swish. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_stone — 돌 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A weighty little stone impact: rounded thok, short dry grit and restrained bass. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_leaf — 풀 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A springy vine-and-leaf impact: a flexible twig thwap and quick leafy flutter. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_lightning — 번개 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A compact electrical contact: one rounded snap and a brief playful buzzing flick. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### impact_metal — 금속 속성 명중

sfx · 0.4초 목표 · one-shot · 3변주 · P1

게임 내 용도: 해당 속성 피격·착탄. 공통 hit과 번갈아 사용하며 전부 중첩하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A muted small silver impact: soft ting, short edged tick, no long ringing blade. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_spark_burst — Pocket Spark 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 spark_burst. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A close handful of small bright magical sparks opens outward in a compact rounded pop. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_ember_ring — Hearth Circle 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 ember_ring. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A warm ring of tiny embers sweeps once around a small circle with a rounded fire swish. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_cinder_fan — Cinder Fan 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 cinder_fan. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Three small warm fire puffs release rapidly in a tight fan, a clear short fluttering rhythm. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_margin_burst — Runaway Footnotes 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 margin_burst. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A bundle of paper footnotes flutters outward, ending in one neat warm magical poof. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_frost_wave — Frosty Whiskers 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 frost_wave. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft icy wave rolls forward with a quick crystalline shush and gentle snow crackles. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_blink_burst — Hop, Then Pop 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 blink_burst. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny cloth-like magical fold pops shut, immediately followed by a neat padded reappearance poof. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_chicken_dash — Definitely a Dragon 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 chicken_dash. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A comic small feathered scurry: rapid soft flutter, two little claw taps and one tiny nonverbal chicken cluck. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_pip_eagle — Please Be a Dragon This Time 전용 특수기

sfx · 2.0초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 pip_eagle. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A compact powerful eagle wingbeat sweeps downward, with a brief small noble bird chirp, lively and storybook-sized. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_vine_snare — Overgrown Greetings 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 vine_snare. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Flexible green vines spring from the ground with a soft woody twang and close leafy winding. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_potion_bomb — Bloop's Best Batch 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 potion_bomb. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A little cork pops, liquid bloops and a small round potion splash blooms with one fizzy bubble. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_thunder_stamp — Three Rumbles 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 thunder_stamp. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Three short low magical wooden thumps in a brisk descending rhythm, each with a tiny tame electrical snap. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_bubble_guard — One More Sip 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 bubble_guard. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A rounded watery bubble inflates with a soft liquid rising glup and settles in a muted glassy shimmer. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_comet_shower — Doodles from Above 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 comet_shower. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Three tiny airy star swooshes descend in a short irregular cluster and land with soft papery spark pops. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_meteor_shower — Warm Meteor Shower 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 meteor_shower. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One warm falling fire meteor: a very short downward whoosh and a compact padded fire impact, no rumbling tail. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_chain_lightning — Dancing Lightning 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 chain_lightning. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Three compact rounded electrical zips hop from point to point in a quick bright zigzag rhythm. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_tidal_surge — Teacup Tide 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 tidal_surge. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small magical tide pushes forward: a rounded rushing splash with a quick soft foam finish. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_frost_nova — Snowflake Surprise 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 frost_nova. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tight circular frost burst blooms with a gentle crystal crack and a short airy snowy spread. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_cyclone — Whisker Whirlwind 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 cyclone. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A quick small wind spiral wraps around once with leafy cloth flutter and a rounded rushing finish. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_stone_quake — Sleepy Mountain 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 stone_quake. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short cartoon earth pulse: one low rounded stone thump and a few dry pebble bounces, no earthquake rumble. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_verdant_grove — Overgrown Tea Garden 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 verdant_grove. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Several tiny magical sprouts unfurl together, springy twig plips and a quick soft green leafy flourish. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_metal_bloom — Silverthorn Blossom 전용 특수기

sfx · 1.2초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 metal_bloom. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. Small silver petals unfold with a controlled muted metallic fan and a short bright rounded glint. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### skill_wind_dragon — It's a Real Dragon! 전용 특수기

sfx · 2.0초 목표 · one-shot · 2변주 · P1

게임 내 용도: 특수기 wind_dragon. 발동 공통 skill 대신 쓰거나 핵심 타격 시점에 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A friendly large magical creature arrives: one rounded woody chest growl and a powerful airy wing sweep, majestic at toy-story scale, no horror roar. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### broom_sweep — 거대 빗자루 쓸기

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 빗자루 횡쓸기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A heavy dry bristle sweep crosses quickly, short wooden handle creak and a padded floor thump. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### broom_stomp — 거대 빗자루 찍기

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 빗자루 지면 찍기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A big hollow wooden handle knocks firmly onto the floor with a small puff of dust, short and comic. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### stamp_windup — 사서 도장 예고

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 도장 예고 시작

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A chunky wooden stamp is lifted with one deliberate ratchet and a tiny paper tension rustle. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### stamp_impact — 사서 도장 찍기

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 도장 실제 착지

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One satisfyingly firm wooden stamp thonk on thick paper with a small magic puff and no bass tail. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### paper_barrage — 책장 탄막

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 장부·사서·마도서 페이지 탄막 공용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A brief tight flutter of three magical paper cards flicked outward, dry, crisp and light. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### topiary_snip — 정원사 가지치기

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 정원사 공격

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One large rounded garden-shear snip with a small dry leaf flutter and a playful woody click. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### vine_warning — 덩굴 지면 예고

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 덩굴 출현 예고

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short low springy wooden tremble and a tiny rising green creak, tension just before a vine erupts. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### seed_shot — 씨앗 발사

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 정원사 씨앗 탄

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A small dry seed pod pops with a soft wooden tick and quick leafy flick. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gull_dive — 갈매기 급강하

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 급강하 동작. 예고와 실제 타격을 분리

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A quick broad feather-and-air downward swoop ending with one padded ground impact, cheeky physical force. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gull_gust — 갈매기 돌풍

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 돌풍 밀기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One short powerful feathered wing flap pushes a rounded gust of air sideways, no sustained wind bed. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### gull_call — 갈매기 보스 울음

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 보스 등장·패턴 전환. 남발하지 않기

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short exaggerated storybook seabird squawk, pushy and slightly ridiculous, natural breath and no human words. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### grimoire_wake — 마도서 각성

sfx · 1.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 마도서 각성·표지 눈 뜸

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A thick leather book creaks open, heavy pages flutter and a small low magical woody resonance wakes, alive and authoritative rather than horror. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### grimoire_page_turn — 마도서 책장 넘김

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 마도서 동작·패턴 연결

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. One large thick magical page flips with a firm paper slap and a brief airy sparkle. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### beam_charge — 빔 예고

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 빔 예고 구간. 실제 길이는 게임 예고 시간에 맞춰 편집

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A short focused magical tension whistle rises steadily with a soft wooden hum, readable increasing energy with no impact at the end. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### beam_release — 빔 발사

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 빔 활성 시작

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A clean rounded magical beam release: one immediate bright whoom with a short smooth airy energy tail, no harsh laser buzz. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### hazard_activate — 바닥 장판 활성

sfx · 0.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 예고 뒤 실제 피해 판정 시작

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A soft low magical floor seal clicks into place with a brief papery pulse and a tight airy flick. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### spellbook_seal — 마도서 봉인·해제

sfx · 1.8초 목표 · one-shot · 2변주 · P1

게임 내 용도: 최종전 종료·봉인 장면

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A living leather book exhales a soft magical puff, thick pages fold together and a warm small final latch clicks. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### voice_cat — 먀말레이드 대화 점음

sfx · 0.25초 목표 · one-shot · 4변주 · P2

게임 내 용도: 대사 한 글자마다가 아닌 짧은 구절 시작에 제한적으로 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny warm nonverbal kitten-like questioning chirrup, softly voiced and charming, one brief syllable with no words. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### voice_teacher — 꾹장님 대화 점음

sfx · 0.25초 목표 · one-shot · 4변주 · P2

게임 내 용도: 대사 한 글자마다가 아닌 짧은 구절 시작에 제한적으로 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny low rounded nonverbal scholarly hm, mildly stern and affectionate, one quick character sound with no words. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### voice_pip — 핍 대화 점음

sfx · 0.25초 목표 · one-shot · 4변주 · P2

게임 내 용도: 대사 한 글자마다가 아닌 짧은 구절 시작에 제한적으로 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny bright friendly squirrel-like questioning chirp, quick and bouncy, one brief nonverbal sound. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### voice_book — 마도서 대화 점음

sfx · 0.25초 목표 · one-shot · 4변주 · P2

게임 내 용도: 대사 한 글자마다가 아닌 짧은 구절 시작에 제한적으로 사용

```text
A single isolated game sound for a charming storybook cat-wizard action roguelite. Tactile, warm, playful and clearly readable on a phone speaker. Precise immediate attack, controlled low end and a short natural tail; a clean dry recording with only a tiny amount of room. No background music, environmental bed, intelligible speech, long cinematic reverb, harsh distortion or silence before the attack. A tiny low papery magical grumble with a wooden resonant edge, mischievously bossy, nonverbal, no scary human whisper. One self-contained cue only, with a complete natural decay. No repetitions, unrelated prelude or extra events.
```

### amb_library — 도서관 작은 공기

ambience · 12초 목표 · loop · 1변주 · P2

게임 내 용도: 도서관 선택 환경 루프

```text
A quiet seamless environment layer for a warm handmade storybook cat-wizard game, natural and soft on phone speakers. No music, intelligible speech, dramatic foreground events or heavy reverberation. A very quiet indoor wooden library air texture with distant gentle paper movement, no voices, obvious footsteps, melody or dramatic events. Keep the texture constant and make the end reconnect naturally to the start; no obvious repeating accent or fade.
```

### amb_garden — 정원 바람

ambience · 12초 목표 · loop · 1변주 · P2

게임 내 용도: 정원 선택 환경 루프

```text
A quiet seamless environment layer for a warm handmade storybook cat-wizard game, natural and soft on phone speakers. No music, intelligible speech, dramatic foreground events or heavy reverberation. A soft small garden breeze with close gentle leaf movement and very sparse distant tiny bird tones, no music, harsh gust or foreground animal. Keep the texture constant and make the end reconnect naturally to the start; no obvious repeating accent or fade.
```

### amb_water — 정원 수로

ambience · 12초 목표 · loop · 1변주 · P2

게임 내 용도: 수로 주변 거리 감쇠 루프

```text
A quiet seamless environment layer for a warm handmade storybook cat-wizard game, natural and soft on phone speakers. No music, intelligible speech, dramatic foreground events or heavy reverberation. A tiny calm shallow stone-channel stream, soft rounded water movement without large splashes or a broad loud hiss. Keep the texture constant and make the end reconnect naturally to the start; no obvious repeating accent or fade.
```

### amb_harbour — 항구 바다

ambience · 12초 목표 · loop · 1변주 · P2

게임 내 용도: 항구 선택 환경 루프

```text
A quiet seamless environment layer for a warm handmade storybook cat-wizard game, natural and soft on phone speakers. No music, intelligible speech, dramatic foreground events or heavy reverberation. Soft small waves brushing a nearby wooden dock with very sparse rope creaks, a gentle breezy seaside texture, no storm or loud gulls. Keep the texture constant and make the end reconnect naturally to the start; no obvious repeating accent or fade.
```

