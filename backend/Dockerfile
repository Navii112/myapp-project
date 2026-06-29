# ===== Build stage =====
FROM amazoncorretto:17.0.12 as build
WORKDIR /app

# 1. 프로젝트 루트를 기준으로 backend 폴더 전체를 복사합니다.
# (그래야 소스코드뿐만 아니라 build.gradle, gradlew 등도 함께 복사되어 빌드가 가능합니다)
COPY backend/ .

# 2. 윈도우 환경에서 넘어온 파일의 실행 권한 문제 방지
RUN chmod +x ./gradlew

# 3. 테스트를 제외하고 백그라운드 데몬 없이 빌드 진행
RUN ./gradlew build -x test --no-daemon

# ===== Run stage =====
FROM amazoncorretto:17.0.12
WORKDIR /app

# 빌드된 jar 파일을 가져옵니다.
COPY --from=build /app/build/libs/*.jar /app/server.jar
EXPOSE 8080

# 컨테이너 안의 환경 변수를 정의하는 구문
# (docker-compose.yml의 environment 설정이 이걸 덮어씁니다)
ENV SPRING_PROFILES_ACTIVE=prod

CMD ["java", "-jar", "/app/server.jar"]