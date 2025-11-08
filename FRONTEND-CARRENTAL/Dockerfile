# Step 1: Use Nginx as base image
FROM nginx:alpine

# Step 2: Copy project files to Nginx web root
COPY . /usr/share/nginx/html

# Step 3: Expose default HTTP port
EXPOSE 80

# Step 4: Start Nginx
CMD ["nginx", "-g", "daemon off;"]
