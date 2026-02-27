# Pull base image for Python
FROM python:3.8-slim

# set working directory in the image
WORKDIR /app

# copy the current directory contents at /app in the image
COPY . /app

# run the application
CMD ["python", "app.py"]