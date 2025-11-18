# 빋르
custom_build (
    # 컨테이너 이미지 이름
    ref = 'catalog-service',
    command = 'gradlew.bat bootBuildImage --imageName %EXPECTED_REF%',
    deps = ['build.gradle', 'src']
)

k8s_yaml(['k8s/deployment.yaml', 'k8s/service.yaml'])

k8s_resource('catalog-service', port_forwards=['9001'])