You may bothered by application installation failed, here is some tips:

1. Nothing output in dashboard installation monitor. This may caused by dpkg lock. You can try following steps: connect to server via SSH, type `box fix dpkg` under root.
2. Installation finished, but the dashboard link displayed as 404 error. This may caused by nginx error. You can easily reinstall this application to solve.
3. Installation finished, but the dashboard link displayed as 502 error, service is active in service management center. Please try `Ctrl + F5` to clean browser cache. 
4. Installation finished, but the dashboard link displayed as 502 error, service is NOT active in service management center. This may caused by software installation failed. This may caused by bad internet connection. You can try to reinstall it with a proxy. Sometimes the application download link may also failed, you can only try it later.
5. Others: If the method above all not works for you, please run `box install APP NAME` and give me your installation log in `/srv/dashboard/db/output.log` for further analyzation.

