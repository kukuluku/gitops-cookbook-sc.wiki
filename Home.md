Welcome to the gitops-cookbook-sc wiki!

[3. Container](https://github.com/kukuluku/gitops-cookbook-sc/wiki/3.-container)<br>
[4. kustomize](https://github.com/kukuluku/gitops-cookbook-sc/wiki/4.-kustomize)<br>
[5. helm](https://github.com/kukuluku/gitops-cookbook-sc/wiki/5.-helm)<br>
[6. tekton](https://github.com/kukuluku/gitops-cookbook-sc/wiki/6.-tekton)<br>
[7. argoCD](https://github.com/kukuluku/gitops-cookbook-sc/wiki/7.-Argo-CD)<br>

<br>

# ETC.
## kustomize vs helm
특징 | Kustomize | Helm
-- | -- | --
설계 철학 | 매니페스트 조합 및 수정 | 패키징 및 템플릿 관리
템플릿 사용 여부 | 사용하지 않음 | Go 템플릿 사용
환경 구성 관리 방식 | kustomization.yaml | values.yaml
의존성 관리 | 지원하지 않음 | 지원 (Chart.yaml)
학습 곡선 | 완만 | 약간 가파름