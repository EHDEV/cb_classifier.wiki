Welcome to the cb_classifier wiki!

ToDo

*Dockerfile*

This file is needs to create a docker image and deploy it

FROM python: 3.5
ADD. /cbapi
WORKDIR /cbapi
RUN pip install -r requirements.txt
ENTRYPOINT ["python", "cb_main.py]
