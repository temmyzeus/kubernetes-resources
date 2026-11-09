ARG BASE_IMAGE=python:3.14.10-alpine

FROM ${BASE_IMAGE}

COPY --chown=root:root ./main.py /usr/src/main.py

ENTRYPOINT [ "python" ]

CMD [ "/usr/src/main.py" ]
