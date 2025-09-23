# Kubernetes com HPA

## Visão Geral

Este guia documenta a implantação e teste de escalonamento automático
(HPA) em um cluster Kubernetes local (Minikube):

-   **Aplicação PHP/Apache (php-apache)**: implantada a partir de um
    `deployment.yaml` e exposta por meio de um `service`.\
-   **Horizontal Pod Autoscaler (HPA)** configurado para monitorar a
    utilização de CPU, com mínimo de 1 e máximo de 5 réplicas.

Observação principal: durante os testes de carga realizados com o
**ApacheBench**, a aplicação escalou de **1 para até 5 réplicas**, pois
a utilização de CPU ultrapassou a meta configurada (10%). Após a redução
da carga, o HPA gradualmente reduziu o número de pods ativos de volta
para 1.

------------------------------------------------------------------------

## Estrutura dos Arquivos

O projeto contém os seguintes arquivos principais:

-   **deployment.yaml**\
    Define o Deployment da aplicação PHP/Apache. Especifica a imagem a
    ser utilizada, número inicial de réplicas e expõe a porta do
    container.

-   **service.yaml**\
    Define o Service para expor a aplicação, permitindo o acesso via
    NodePort e criação de um túnel pelo Minikube.

-   **hpa.yaml**\
    Define o Horizontal Pod Autoscaler (HPA), responsável por ajustar
    automaticamente o número de réplicas da aplicação conforme o uso de
    CPU.

------------------------------------------------------------------------

## Passos Executados e Comandos Utilizados

### 1. Aplicar Deployment e Service

``` bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Esses comandos criam o deployment da aplicação PHP/Apache e o serviço
que a expõe no cluster.

### 2. Acessar o Service pelo Minikube

``` bash
minikube service php-apache-service
```

Esse comando abre um túnel e fornece uma URL de acesso local à
aplicação:

![Minikube Service](./imagens/minikube-service.png)

### 3. Habilitar o Metrics Server (necessário para o HPA)

``` bash
minikube addons enable metrics-server
```

### 4. Criar o Horizontal Pod Autoscaler

``` bash
kubectl apply -f hpa.yaml
```

### 5. Acompanhar o comportamento do HPA

``` bash
kubectl get hpa -w
```

Esse comando mostra em tempo real como o HPA ajusta as réplicas de
acordo com a utilização de CPU.

![HPA em execução](./imagens/hpa-execucao.png)

### 6. Teste de Carga com ApacheBench

``` bash
ab -n 10000 -c 100 http://127.0.0.1:<PORT>/
```

Executa um teste de carga enviando 10.000 requisições simultâneas com
concorrência de 100 usuários virtuais.

------------------------------------------------------------------------

## Resultado Final

Durante os testes de carga com o ApacheBench, foi possível observar o
seguinte:

-   O **serviço php-apache** ficou acessível localmente através do túnel
    criado pelo Minikube:

![Minikube Service](./imagens/minikube-service.png)

-   O **HPA reagiu ao aumento do consumo de CPU**, escalando o número de
    réplicas de 1 até 5 quando a carga ultrapassou a meta de 10%. Após o
    fim do teste, o número de réplicas voltou gradualmente para 1:

![HPA em execução](./imagens/hpa-execucao.png)

Esses resultados demonstram o funcionamento do escalonamento automático
no Kubernetes usando HPA, permitindo que a aplicação PHP/Apache se
adapte dinamicamente à carga de trabalho.
