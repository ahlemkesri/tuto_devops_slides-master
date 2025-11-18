# syntax=docker/dockerfile:1

# Stage 1: Dependencies
FROM node:20-alpine 
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm i --omit=dev


# Copy application code
COPY . .

# Expose the port the app runs on
EXPOSE 3000



# Run the application
CMD ["node", "server.js"]
