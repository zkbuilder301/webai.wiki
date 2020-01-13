Hi Thabang,

I checked your WML service instance and i see that you have an model deployed in your machine learning service :- 701c17b8-3637-4fb5-a35f-97e8976704bd - WatsonMachineLearning.
Deployment Details:-

{
    "resources": [
        {
            "metadata": {
                "parent": {
                    "href": ""
                },
                "guid": "d712faf3-304d-4ebf-a087-90d6fb3c5cf8",
                "modified_at": "",
                "created_at": "2019-12-15T13:23:23.658Z",
                "href": "/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8"
            },
            "entity": {
                "name": "Gosales Deployment",
                "custom": {},
                "online": {},
                "description": "",
                "tags": [
                    {
                        "value": "dsx-autoai",
                        "description": "An identifier for distinguishing v4 deployments created from Watson Studio AutoAI"
                    }
                ],
                "status": {
                    "state": "ready",
                    "online_url": {
                        "url": "https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions"
                    }
                },
                "asset": {
                    "href": "/v4/models/ae8be46a-c73b-4355-a760-dc038aad4f66?rev=8425e8ca-6495-4c31-9608-f7e5197f9c2a"
                },
                "auto_redeploy": false
            }
        }
    ]
}


The model is deployed using AutoAI. Now this model is V4 based model and i see in your code that you are trying to score it using V3 Based url.

I was able to score your model using following endpoint using V4 api and it worked.
You should make changes in your code to support scoring using V4 API in your service-client.js to support scoring like below nodejs script.
https://github.com/maexx393/webai/blob/master/server/service-client.js

var request = require("request");

var options = { method: 'POST',
  url: 'https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions',
  headers: 
   { 'Postman-Token': 'bdf71fd9-6123-4667-8521-910fa10837d4',
     'cache-control': 'no-cache',
     'ML-Instance-ID': '701c17b8-3637-4fb5-a35f-97e8976704bd',
     Authorization: 'Bearer eyJraWQiOiIyMDE5MDcyNCIsImFsZyI6IlJTMjU2In0.eyJpYW1faWQiOiJpYW0tU2VydmljZUlkLWY0MGRiZmY3LTY4OGEtNDIyZS04YmJjLWQwY2EwNWJmNGU3NyIsImlkIjoiaWFtLVNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJyZWFsbWlkIjoiaWFtIiwiaWRlbnRpZmllciI6IlNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJzdWIiOiJTZXJ2aWNlSWQtZjQwZGJmZjctNjg4YS00MjJlLThiYmMtZDBjYTA1YmY0ZTc3Iiwic3ViX3R5cGUiOiJTZXJ2aWNlSWQiLCJhY2NvdW50Ijp7InZhbGlkIjp0cnVlLCJic3MiOiI5NDIzYzFkZDcwOGY0MjhhYjAzZmU1Mzc2MjZkYjIwNSJ9LCJpYXQiOjE1Nzg5NDI4MzQsImV4cCI6MTU3ODk0NjQzNCwiaXNzIjoiaHR0cHM6Ly9pYW0uY2xvdWQuaWJtLmNvbS9pZGVudGl0eSIsImdyYW50X3R5cGUiOiJ1cm46aWJtOnBhcmFtczpvYXV0aDpncmFudC10eXBlOmFwaWtleSIsInNjb3BlIjoiaWJtIG9wZW5pZCIsImNsaWVudF9pZCI6ImRlZmF1bHQiLCJhY3IiOjEsImFtciI6WyJwd2QiXX0.FIlFGtHQbeBzQm7t1KRezsnWCh7IE41VNhySGrmpLlkye_Eydj9bMgDAh98S4kbQGKtW5NjZQyN3REHjoVDA2gcviaNdACrq2mC89AiQV3x-u-1FdBF1xJ73v3Ko4JJayZNkz37SomSBcYaiOkSnEkFT5hbSnnHcz1qEwQLhhqlIw-wZo43-1Pkwz5MvH4aSyFc2N5RWO-RJBXMDgLPajHvPYfqj-OqPu4cQWJyIOdclKXEn4WdonRrdrPVkBXXoNr90iAin84h3FErNC3m2_FvFneLiGlXHzex-z65Hl30261B-ZqClKCo-iTNFGSzfHlxDaIinV3VBckGCOYeSWQ',
     Accept: 'application/json',
     'Content-Type': 'application/json' },
  body: 
   { input_data: 
      [ { fields: 
           [ 'GENDER',
             'AGE',
             'MARITAL_STATUS',
             'PROFESSION',
             'PRODUCT_LINE',
             'PURCHASE_AMOUNT' ],
          values: [ [ 'M', 22, 'Married', 'Student', 'CAMPING EQUIPMENT', 2000 ] ] } ] },
  json: true };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

or

curl -X POST \
  https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer eyJraWQiOiIyMDE5MDcyNCIsImFsZyI6IlJTMjU2In0.eyJpYW1faWQiOiJpYW0tU2VydmljZUlkLWY0MGRiZmY3LTY4OGEtNDIyZS04YmJjLWQwY2EwNWJmNGU3NyIsImlkIjoiaWFtLVNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJyZWFsbWlkIjoiaWFtIiwiaWRlbnRpZmllciI6IlNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJzdWIiOiJTZXJ2aWNlSWQtZjQwZGJmZjctNjg4YS00MjJlLThiYmMtZDBjYTA1YmY0ZTc3Iiwic3ViX3R5cGUiOiJTZXJ2aWNlSWQiLCJhY2NvdW50Ijp7InZhbGlkIjp0cnVlLCJic3MiOiI5NDIzYzFkZDcwOGY0MjhhYjAzZmU1Mzc2MjZkYjIwNSJ9LCJpYXQiOjE1Nzg5NDI4MzQsImV4cCI6MTU3ODk0NjQzNCwiaXNzIjoiaHR0cHM6Ly9pYW0uY2xvdWQuaWJtLmNvbS9pZGVudGl0eSIsImdyYW50X3R5cGUiOiJ1cm46aWJtOnBhcmFtczpvYXV0aDpncmFudC10eXBlOmFwaWtleSIsInNjb3BlIjoiaWJtIG9wZW5pZCIsImNsaWVudF9pZCI6ImRlZmF1bHQiLCJhY3IiOjEsImFtciI6WyJwd2QiXX0.FIlFGtHQbeBzQm7t1KRezsnWCh7IE41VNhySGrmpLlkye_Eydj9bMgDAh98S4kbQGKtW5NjZQyN3REHjoVDA2gcviaNdACrq2mC89AiQV3x-u-1FdBF1xJ73v3Ko4JJayZNkz37SomSBcYaiOkSnEkFT5hbSnnHcz1qEwQLhhqlIw-wZo43-1Pkwz5MvH4aSyFc2N5RWO-RJBXMDgLPajHvPYfqj-OqPu4cQWJyIOdclKXEn4WdonRrdrPVkBXXoNr90iAin84h3FErNC3m2_FvFneLiGlXHzex-z65Hl30261B-ZqClKCo-iTNFGSzfHlxDaIinV3VBckGCOYeSWQ' \
  -H 'Content-Type: application/json' \
  -H 'ML-Instance-ID: 701c17b8-3637-4fb5-a35f-97e8976704bd' \
  -H 'Postman-Token: 28d99bcb-79df-4269-a62c-1272bc010a83' \
  -H 'cache-control: no-cache' \
  -d '{"input_data": [{"fields":["GENDER","AGE","MARITAL_STATUS","PROFESSION","PRODUCT_LINE","PURCHASE_AMOUNT"],"values":[["M",22,"Married","Student","CAMPING EQUIPMENT",2000]]}]}

'
Which provided following prediction:-

{
    "predictions": [
        {
            "fields": [
                "prediction",
                "probability"
            ],
            "values": [
                [
                    "Camping Equipment",
                    [
                        0.4545905212088105,
                        0.15128296661119187,
                        0.12118494665002828,
                        0.047248962517564067,
                        0.22569260301240537
                    ]
                ]
            ]
        }
    ]
}

While we are certainly here to help with all the product related issues.
For any open source projects or github samples or any programming specific question, we suggest customer to post issues in the forum or stackoverflow:-
 - For programming questions, go to the Watson forums on Stack Overflow: https://stackoverflow.com/search?tab=newest&q=watson studio
   - For questions and comments about Watson products and services, go to the Watson forum on developerWorks: https://developer.ibm.com/answers/

In this particular case, i would suggest to open issue here if you need further help:-
https://github.com/pmservice/product-line-prediction/issues

I hope above helps, please do let us know if you have any questions or concerns with respect to the solution provided above and we would certainly help.

Thanks,
Charles.
IBM Cloud Support.
charles gomes [IBMid-ccgomes@us.ibm.com]
2020-01-13 21:59:07
Close notes: Hi Thabang,

I checked your WML service instance and i see that you have an model deployed in your machine learning service :- 701c17b8-3637-4fb5-a35f-97e8976704bd - WatsonMachineLearning.
Deployment Details:-

{
    "resources": [
        {
            "metadata": {
                "parent": {
                    "href": ""
                },
                "guid": "d712faf3-304d-4ebf-a087-90d6fb3c5cf8",
                "modified_at": "",
                "created_at": "2019-12-15T13:23:23.658Z",
                "href": "/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8"
            },
            "entity": {
                "name": "Gosales Deployment",
                "custom": {},
                "online": {},
                "description": "",
                "tags": [
                    {
                        "value": "dsx-autoai",
                        "description": "An identifier for distinguishing v4 deployments created from Watson Studio AutoAI"
                    }
                ],
                "status": {
                    "state": "ready",
                    "online_url": {
                        "url": "https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions"
                    }
                },
                "asset": {
                    "href": "/v4/models/ae8be46a-c73b-4355-a760-dc038aad4f66?rev=8425e8ca-6495-4c31-9608-f7e5197f9c2a"
                },
                "auto_redeploy": false
            }
        }
    ]
}


The model is deployed using AutoAI. Now this model is V4 based model and i see in your code that you are trying to score it using V3 Based url.

I was able to score your model using following endpoint using V4 api and it worked.
You should make changes in your code to support scoring using V4 API in your service-client.js to support scoring like below nodejs script.
https://github.com/maexx393/webai/blob/master/server/service-client.js

var request = require("request");

var options = { method: 'POST',
  url: 'https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions',
  headers: 
   { 'Postman-Token': 'bdf71fd9-6123-4667-8521-910fa10837d4',
     'cache-control': 'no-cache',
     'ML-Instance-ID': '701c17b8-3637-4fb5-a35f-97e8976704bd',
     Authorization: 'Bearer eyJraWQiOiIyMDE5MDcyNCIsImFsZyI6IlJTMjU2In0.eyJpYW1faWQiOiJpYW0tU2VydmljZUlkLWY0MGRiZmY3LTY4OGEtNDIyZS04YmJjLWQwY2EwNWJmNGU3NyIsImlkIjoiaWFtLVNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJyZWFsbWlkIjoiaWFtIiwiaWRlbnRpZmllciI6IlNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJzdWIiOiJTZXJ2aWNlSWQtZjQwZGJmZjctNjg4YS00MjJlLThiYmMtZDBjYTA1YmY0ZTc3Iiwic3ViX3R5cGUiOiJTZXJ2aWNlSWQiLCJhY2NvdW50Ijp7InZhbGlkIjp0cnVlLCJic3MiOiI5NDIzYzFkZDcwOGY0MjhhYjAzZmU1Mzc2MjZkYjIwNSJ9LCJpYXQiOjE1Nzg5NDI4MzQsImV4cCI6MTU3ODk0NjQzNCwiaXNzIjoiaHR0cHM6Ly9pYW0uY2xvdWQuaWJtLmNvbS9pZGVudGl0eSIsImdyYW50X3R5cGUiOiJ1cm46aWJtOnBhcmFtczpvYXV0aDpncmFudC10eXBlOmFwaWtleSIsInNjb3BlIjoiaWJtIG9wZW5pZCIsImNsaWVudF9pZCI6ImRlZmF1bHQiLCJhY3IiOjEsImFtciI6WyJwd2QiXX0.FIlFGtHQbeBzQm7t1KRezsnWCh7IE41VNhySGrmpLlkye_Eydj9bMgDAh98S4kbQGKtW5NjZQyN3REHjoVDA2gcviaNdACrq2mC89AiQV3x-u-1FdBF1xJ73v3Ko4JJayZNkz37SomSBcYaiOkSnEkFT5hbSnnHcz1qEwQLhhqlIw-wZo43-1Pkwz5MvH4aSyFc2N5RWO-RJBXMDgLPajHvPYfqj-OqPu4cQWJyIOdclKXEn4WdonRrdrPVkBXXoNr90iAin84h3FErNC3m2_FvFneLiGlXHzex-z65Hl30261B-ZqClKCo-iTNFGSzfHlxDaIinV3VBckGCOYeSWQ',
     Accept: 'application/json',
     'Content-Type': 'application/json' },
  body: 
   { input_data: 
      [ { fields: 
           [ 'GENDER',
             'AGE',
             'MARITAL_STATUS',
             'PROFESSION',
             'PRODUCT_LINE',
             'PURCHASE_AMOUNT' ],
          values: [ [ 'M', 22, 'Married', 'Student', 'CAMPING EQUIPMENT', 2000 ] ] } ] },
  json: true };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

or

curl -X POST \
  https://eu-gb.ml.cloud.ibm.com/v4/deployments/d712faf3-304d-4ebf-a087-90d6fb3c5cf8/predictions \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer eyJraWQiOiIyMDE5MDcyNCIsImFsZyI6IlJTMjU2In0.eyJpYW1faWQiOiJpYW0tU2VydmljZUlkLWY0MGRiZmY3LTY4OGEtNDIyZS04YmJjLWQwY2EwNWJmNGU3NyIsImlkIjoiaWFtLVNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJyZWFsbWlkIjoiaWFtIiwiaWRlbnRpZmllciI6IlNlcnZpY2VJZC1mNDBkYmZmNy02ODhhLTQyMmUtOGJiYy1kMGNhMDViZjRlNzciLCJzdWIiOiJTZXJ2aWNlSWQtZjQwZGJmZjctNjg4YS00MjJlLThiYmMtZDBjYTA1YmY0ZTc3Iiwic3ViX3R5cGUiOiJTZXJ2aWNlSWQiLCJhY2NvdW50Ijp7InZhbGlkIjp0cnVlLCJic3MiOiI5NDIzYzFkZDcwOGY0MjhhYjAzZmU1Mzc2MjZkYjIwNSJ9LCJpYXQiOjE1Nzg5NDI4MzQsImV4cCI6MTU3ODk0NjQzNCwiaXNzIjoiaHR0cHM6Ly9pYW0uY2xvdWQuaWJtLmNvbS9pZGVudGl0eSIsImdyYW50X3R5cGUiOiJ1cm46aWJtOnBhcmFtczpvYXV0aDpncmFudC10eXBlOmFwaWtleSIsInNjb3BlIjoiaWJtIG9wZW5pZCIsImNsaWVudF9pZCI6ImRlZmF1bHQiLCJhY3IiOjEsImFtciI6WyJwd2QiXX0.FIlFGtHQbeBzQm7t1KRezsnWCh7IE41VNhySGrmpLlkye_Eydj9bMgDAh98S4kbQGKtW5NjZQyN3REHjoVDA2gcviaNdACrq2mC89AiQV3x-u-1FdBF1xJ73v3Ko4JJayZNkz37SomSBcYaiOkSnEkFT5hbSnnHcz1qEwQLhhqlIw-wZo43-1Pkwz5MvH4aSyFc2N5RWO-RJBXMDgLPajHvPYfqj-OqPu4cQWJyIOdclKXEn4WdonRrdrPVkBXXoNr90iAin84h3FErNC3m2_FvFneLiGlXHzex-z65Hl30261B-ZqClKCo-iTNFGSzfHlxDaIinV3VBckGCOYeSWQ' \
  -H 'Content-Type: application/json' \
  -H 'ML-Instance-ID: 701c17b8-3637-4fb5-a35f-97e8976704bd' \
  -H 'Postman-Token: 28d99bcb-79df-4269-a62c-1272bc010a83' \
  -H 'cache-control: no-cache' \
  -d '{"input_data": [{"fields":["GENDER","AGE","MARITAL_STATUS","PROFESSION","PRODUCT_LINE","PURCHASE_AMOUNT"],"values":[["M",22,"Married","Student","CAMPING EQUIPMENT",2000]]}]}

'
Which provided following prediction:-

{
    "predictions": [
        {
            "fields": [
                "prediction",
                "probability"
            ],
            "values": [
                [
                    "Camping Equipment",
                    [
                        0.4545905212088105,
                        0.15128296661119187,
                        0.12118494665002828,
                        0.047248962517564067,
                        0.22569260301240537
                    ]
                ]
            ]
        }
    ]
}

While we are certainly here to help with all the product related issues.
For any open source projects or github samples or any programming specific question, we suggest customer to post issues in the forum or stackoverflow:-
 - For programming questions, go to the Watson forums on Stack Overflow: https://stackoverflow.com/search?tab=newest&q=watson studio
   - For questions and comments about Watson products and services, go to the Watson forum on developerWorks: https://developer.ibm.com/answers/

In this particular case, i would suggest to open issue here if you need further help:-
https://github.com/pmservice/product-line-prediction/issues

I hope above helps, please do let us know if you have any questions or concerns with respect to the solution provided above and we would certainly help.

Thanks,
Charles.
IBM Cloud Support.