# Django Full Hot-Reload Setup (.py + html/css/js)

To enable instant server restarts for Python (`.py`) files and automatic browser refreshes for templates and static files (`.html`, `.css`, `.js`) on Windows, configure **Watchman**, **`pywatchman`**, and **`django-browser-reload`**.

## 1. Install Watchman Manually (System-Level)

Watchman replaces Django's default `StatReloader` with OS-level file change notifications.

1. Download the latest Windows release zip (`watchman-v...-windows.zip`) from the official Watchman GitHub Releases page (`github.com/facebook/watchman/releases`).
2. Extract the archive to a permanent folder, such as `C:\watchman`.
3. Add the folder containing `watchman.exe` (e.g., `C:\watchman\bin`) to your Windows **System PATH**:
   * Press `Win + S`, search for **Environment Variables**, and open **Edit the system environment variables**.
   * Click **Environment Variables...**, select **Path** under *System variables*, and click **Edit**.
   * Click **New**, enter `C:\watchman\bin` (verify `watchman.exe` is directly inside that folder), and click **OK** on all dialogs.
4. Open a **new PowerShell window** and verify the installation:

```powershell
watchman --version
```

## 2. Install Python Packages (Inside Activated `.venv`)

Activate your virtual environment and install both the Watchman Python connector and the browser-reload package:

```powershell
.\.venv\Scripts\Activate.ps1
pip install pywatchman django-browser-reload
```

## 3. Configure Django (`settings.py` & `urls.py`)

### `settings.py`

Ensure `DEBUG = True`, then register `django_browser_reload` in `INSTALLED_APPS` and `MIDDLEWARE`:

```python
INSTALLED_APPS = [
    ...,
    "django_browser_reload",
]

MIDDLEWARE = [
    ...,
    # Place near the bottom (after any encoding middleware like GZipMiddleware)
    "django_browser_reload.middleware.BrowserReloadMiddleware",
]
```

### `urls.py`

Add the reload endpoint to your project's root `urls.py`:

```python
from django.urls import include, path

urlpatterns = [
    ...,
    path("__reload__/", include("django_browser_reload.urls")),
]
```

## 4. Run and Verify

1. Ensure your HTML templates include a closing `</body>` tag (required for `django-browser-reload` to inject its script).
2. Always start the server using `python` (not `py`) so reload subprocesses stay inside your active `.venv`:

```powershell
python manage.py runserver
```

3. Confirm the terminal startup message reads:

```text
Watching for file changes with WatchmanReloader
```
