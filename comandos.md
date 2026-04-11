        Crear SVC de forma imperativa
kubectl expose pod backend --port=80 --name=backend-svc
kubectl expose pod frontend --port=80 --name=frontend-svc

        Como veo que worker tiene el ingress
k get pods -n ingress-nginx -o wide