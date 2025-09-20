version: '3.3'

services:
  # MongoDB 3.6 - CRITICAL: Don't use newer versions!
  mongodb:
    image: mongo:3.6
    container_name: nightscout-mongodb
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: [SECURE_PASSWORD_HERE]
    networks:
      - nightscout-net
    mem_limit: 400m
    # Optimized for DS220+ limited resources
    command: mongod --smallfiles --oplogSize 128 --storageEngine wiredTiger --wiredTigerCacheSizeGB 0.25

  # Nightscout Application
  nightscout:
    image: nightscout/cgm-remote-monitor:latest
    container_name: nightscout-app
    restart: unless-stopped
    depends_on:
      - mongodb
    environment:
      # MongoDB Connection
      MONGODB_URI: mongodb://admin:[MONGO_PASSWORD]@mongodb:27017/nightscout?authSource=admin
      
      # API Configuration - CRITICAL: Save this!
      API_SECRET: [YOUR_API_SECRET_HERE]
      
      # Basic Settings
      NODE_ENV: production
      TZ: Europe/Amsterdam
      DISPLAY_UNITS: mmol  # or mgdl
      
      # Minimal plugins for performance
      ENABLE: careportal basal iob cob bwp rawbg direction
      
      # Performance optimization for limited RAM
      NODE_OPTIONS: --max-old-space-size=256
      
      # Required for local network access
      INSECURE_USE_HTTP: "true"
      
    ports:
      - "1337:1337"
    networks:
      - nightscout-net
    mem_limit: 300m

  # LibreLink Bridge
  librelink:
    image: timoschlueter/nightscout-librelink-up:latest
    container_name: nightscout-librelink-up
    restart: unless-stopped
    depends_on:
      - nightscout
    environment:
      # LibreView Credentials
      LINK_UP_USERNAME: "[YOUR_LIBREVIEW_EMAIL]"
      LINK_UP_PASSWORD: "[YOUR_LIBREVIEW_PASSWORD]"
      LINK_UP_REGION: "EU"  # or US
      
      # CRITICAL: NO http:// prefix!
      NIGHTSCOUT_URL: "nightscout-app:1337"
      
      # CRITICAL: Must be SHA1 hash of API_SECRET!
      NIGHTSCOUT_API_TOKEN: "[SHA1_HASH_OF_API_SECRET]"
      
      NIGHTSCOUT_DISABLE_HTTPS: "true"
      LOG_LEVEL: "info"
      
      # Update interval in minutes
      LINK_UP_TIME_INTERVAL: "1"
      
    networks:
      - nightscout-net
    mem_limit: 128m

networks:
  nightscout-net:
    driver: bridge
