FROM python:3.12

COPY src /opt/api
WORKDIR /opt/api
RUN pip install --root-user-action ignore -r requirements.txt

EXPOSE 9000
ENV DB_URL=''

CMD ["uvicorn", "movieapi.main:app",  "--host", "0.0.0.0", "--port", "9000"]