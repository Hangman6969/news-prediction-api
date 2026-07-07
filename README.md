# news-prediction-api
# News Prediction API Demo

This project is a Next.js frontend for a DistilBERT AG News classifier deployed on KServe.

## Prerequisites

- Kubernetes cluster with KServe
- DistilBERT AG News predictor deployed
- kubectl configured
- Node.js 24+
- npm

---

## 1. Verify the predictor is running

```bash
kubectl get pods -n kubeflow-user-example-com | grep distilbert-agnews
```

Example:

```text
distilbert-agnews-predictor-00001-deployment-7cf8cc5856-jdrbn
```

---

## 2. Test the model from inside the pod

```bash
kubectl exec -n kubeflow-user-example-com \
  $(kubectl get pods -n kubeflow-user-example-com | grep distilbert-agnews-predictor | awk '{print $1}') \
  -c kserve-container -- \
  curl -s -X POST http://localhost:8080/v1/models/distilbert-agnews:predict \
  -H "Content-Type: application/json" \
  -d '{"instances": ["The stock market rallied today on strong earnings"]}'
```

Example response:

```json
{"predictions":[2]}
```

---

## 3. Port-forward the predictor

```bash
kubectl port-forward -n kubeflow-user-example-com \
pod/distilbert-agnews-predictor-00001-deployment-7cf8cc5856-jdrbn \
8080:8080
```

Leave this terminal running.

---

## 4. Verify the port-forward

Open another terminal:

```bash
curl -X POST \
http://localhost:8080/v1/models/distilbert-agnews:predict \
-H "Content-Type: application/json" \
-d '{
  "instances": [
    "The stock market rallied today on strong earnings"
  ]
}'
```

Example response:

```json
{"predictions":[2]}
```

---

## 5. Install dependencies

```bash
npm install
```

---

## 6. Start the frontend

```bash
npm run dev
```

Example:

```text
▲ Next.js 16.x

Local:   http://localhost:3000
Network: http://10.79.99.138:3000
```

---

## 7. Open the application

```
http://localhost:3000
```

The frontend sends requests to:

```
POST /api/predict
```

which proxies to:

```
http://localhost:8080/v1/models/distilbert-agnews:predict
```

---

## Example Request

```json
{
  "instances": [
    "The stock market rallied today on strong earnings"
  ]
}
```

---

## Example Response

```json
{
  "predictions": [
    2
  ]
}
```

---

## Workflow

1. Verify the predictor pod.
2. Test inference inside the pod.
3. Port-forward the predictor.
4. Verify the local endpoint with curl.
5. Install dependencies.
6. Run `npm run dev`.
7. Open the application in a browser.
