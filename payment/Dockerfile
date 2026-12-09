FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY requirements.txt ./
RUN pip install -r requirements.txt
COPY *.py ./
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
ENV CART_HOST="cart"
ENV CART_PORT="8080"
ENV USER_HOST="user" 
ENV USER_PORT="8080"
ENV AMQP_HOST="rabbitmq"
ENV AMQP_USER="roboshop"
ENV AMQP_PASS="roboshop123"
    
