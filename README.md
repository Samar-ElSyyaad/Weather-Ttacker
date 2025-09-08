
# Weather API Service

A lightweight RESTful API service built in Go that fetches current weather data from OpenWeatherMap.

## ✨ Features

-   **RESTful Endpoints** - Clean HTTP API design
-   **Real-time Weather Data** - Current temperature information
-   **JSON Responses** - Machine-readable output format
-   **Secure Configuration** - External API key management
-   **Simple Deployment** - Single binary with minimal dependencies

## 🛠️ Technology Stack

-   **Go** (Golang 1.16+)
-   **Standard Library** - `net/http`, `encoding/json`
-   **OpenWeatherMap API** - Weather data provider

## 📁 Project Structure

```
.
├── main.go                 # Application entry point
├── .apiConfig             # API configuration file
├── go.mod                 # Go module definition
└── README.md              # Project documentation
```

## 🚀 Quick Start

### Prerequisites

-   Go 1.16 or later
-   OpenWeatherMap API key

### Installation

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd weather-api
    ```

2.  **Configure API key**
    ```bash
    echo '{"OpenWeatherMapApiKey":"your-api-key-here"}' > .apiConfig
    ```

3.  **Run the application**
    ```bash
    go run main.go
    ```

## 📖 API Usage

### Health Check
```http
GET /hello
```

**Response:**
```text
hello from go!
```

### Get Weather Data
```http
GET /weather/{city}
```

**Example Request:**
```bash
curl http://localhost:8080/weather/london
```

**Example Response:**
```json
{
  "name": "London",
  "main": {
    "kelvin": 288.15
  }
}
```

## ⚙️ Configuration

Create `.apiConfig` file:
```json
{
  "OpenWeatherMapApiKey": "your_actual_api_key_here"
}
```

> **Warning:** Never commit `.apiConfig` to version control. Add it to `.gitignore`

## 🏃‍♂️ Running the Service

**Development mode:**
```bash
go run main.go
```

**Production build:**
```bash
go build -o weather-api
./weather-api
```

## 🔧 Development

**Server runs on:** `http://localhost:8080`

**Supported endpoints:**
- `GET /hello` - Health check
- `GET /weather/{city}` - Weather data

## 📝 License

MIT License - see LICENSE file for details
