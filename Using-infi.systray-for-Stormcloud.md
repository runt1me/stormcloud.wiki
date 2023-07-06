Example of how to build a function in infi.systray for the System Tray menu: 
```
    systray_menu_options = (
        (
            "Backup now",
            None,
            lambda x: backup_utils.perform_backup(
                settings['BACKUP_PATHS'],
                settings['RECURSIVE_BACKUP_PATHS'],
                settings['API_KEY'],
                settings['AGENT_ID'],
                settings['SECRET_KEY'],
                hash_db_conn,
                ignore_hash_db
            )
        )
    ,)
    systray = SysTrayIcon("stormcloud.ico", "Stormcloud Backup Engine", systray_menu_options)
    systray.start()
```