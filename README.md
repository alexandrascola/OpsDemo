# OpsDemo

## Project Description

This is an ASP.NET Core application that demonstrates request logging, file-based logs, and a health check endpoint.

## How to Run

1. Open the project in Visual Studio.
2. Run the application.
3. In Command Prompt, navigate to the project folder.
4. Test the main endpoint with (your local host, represented by XXXX below):

```text
curl http://localhost:XXXX
```

5. Test the health endpoint with:

```text
curl http://localhost:XXXX/health
```

6. Check the log file to verify that requests are being recorded.

## Sample Health Check JSON

```json
{
  "status": "Healthy",
  "appVersion": "1.0.0",
  "timestamp": "2026-12-03T12:32:54.7266786Z",
  "diskFreeBytes": 26047258624
}
```

## Sample Log Entries

```text
2026-12-03T00:31:45.9349895Z | GET | / | 200 | 20 ms
2026-12-03T00:31:57.0082534Z | GET | /health | 200 | 60 ms
2026-12-03T12:32:12.7343405Z | GET | / | 200 | 8 ms
2026-12-03T12:32:43.8326370Z | GET | / | 200 | 0 ms
2026-12-03T12:32:54.7537418Z | GET | /health | 200 | 33 ms
```

## Screenshots

### Main Endpoint Test

![Main endpoint test](screenshots/hello.png)


### Health Check Test

![Health check test](screenshots/health-12-02.png)


### Second Health Check Test

![Second health check test](screenshots/health-12-03.png)


### Log File

![Log file](screenshots/log-12-03.png)
