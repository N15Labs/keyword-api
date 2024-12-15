web: python -m waitress --listen=0.0.0.0:$PORT app_yake:app
python-3.8.12
echo "Starting MongoDB"
mkdir -p $MONGO_DATA_DIR
mongod --dbpath $MONGO_DATA_DIR --bind_ip 127.0.0.1 &
