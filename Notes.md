Welcome to the cb_classifier wiki!

api:

/clickbait/predict POST

1. load model
2. predict
3. return probabilities as json
    {'clickbait_probability: 0.95}


/clickbait/train GET

1. call cb_classifier.train()
2. return 'successfully trained'

Object Oriented 

ToDo

*Dockerfile*

This file is needs to create a docker image and deploy it

FROM python: 3.5
ADD. /cbapi
WORKDIR /cbapi
RUN pip install -r requirements.txt
ENTRYPOINT ["python", "cb_main.py]

