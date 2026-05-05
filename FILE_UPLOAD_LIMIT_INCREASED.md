# File Upload Limit Increased to 350MB ✅

## Change Made

Increased the maximum file upload size from **200MB** to **350MB**.

## Files Modified

### 1. `.streamlit/config.toml`

Added the `maxUploadSize` setting:

```toml
[server]
headless = true
enableCORS = false
port = 8501
maxUploadSize = 350  # ← New: 350MB limit
```

### 2. `streamlit_app.py`

Added help text to show the limit:

```python
uploaded_file = st.file_uploader(
    "Upload log file",
    type=["log", "txt", "asc", "csv", "json", "gps", "gpf", "ASCII", "ABBREV_ASCII"],
    help="Maximum file size: 350MB"  # ← New: Shows limit to users
)
```

## How It Works

- **`maxUploadSize`** is specified in **megabytes (MB)**
- Streamlit will now accept files up to 350MB
- Users will see "Maximum file size: 350MB" when hovering over the upload widget

## Restart Required

For the config change to take effect, restart the app:

```bash
./restart_app.bat
```

Or manually:
```bash
Ctrl+C  # Stop current app
streamlit run streamlit_app.py
```

## Testing

After restart:
1. Try uploading a file larger than 200MB but smaller than 350MB
2. It should upload successfully without the "200MB or less" error
3. Files larger than 350MB will show an error

## Note

If you need to increase the limit further in the future, just change the `maxUploadSize` value in `.streamlit/config.toml` and restart the app.

For example, for 500MB:
```toml
maxUploadSize = 500
```
