# DayToCourse
AI 기반 데이트 코스 추천 생성 서비스

## 개요

## 서비스 주요 기능

## Architecture

## System Workflow

## Agent System
 - Main Agent
   - Main Agent는 사용자의 자연어 입력을 분석해 구조화된 정보로 변환하고, 추천 흐름 전체를 조율하는 중심 역할을 수행합니다.
     - Main agent 데이터 수집
    
     - Main agent 처리 흐름
    
 - Place Agent

 - RAG Agent
   1. 데이터 수신 및 데이터 필터링
      - Main Agent에서 받은 카테고리 별로 위도/경도 반경 1.5KM 필터링
   2. RAG 검색
      - Main Agent에서 받은 검색용 문구로 필터링된 장소 리스트에서 유사 장소 검색
   3. 카테고리별 후보 리스트 선정
      - 장소 카테고리별 후보 장소 리스트 생성 후 다양한 조합 구성
   4. LLM 기반 코스 선정
      - 사용자 정보를 활용해 LLM 기반으로 최적의 코스 3개 선정
   5. 코스 추천 결과 전송
      - 코스 추천 결과를 Main Agent에게 전송

## Database



