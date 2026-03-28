**EN**:
- I click on the timer window, but the click registers on the window underneath it.

Answer: PhasmoTimer is a full-screen transparent overlay, and to allow you to click through it, it ceases to be the active window after the first click on another window (even though it remains visually on top). That is how it is designed to work. If you need to click on the timer window again, rather than through it, simply press Alt-Tab to switch to the timer overlay, then hover the cursor over the timer window and click on it.


- I can’t set the exact size of the timer window.

Answer: Hold down Ctrl and click on the slider. You can then enter the exact value using the keyboard.


- When launching OBS and the game, the timer appears to lag.

Answer: Try changing the ‘Hardware-accelerated GPU scheduling’ setting in your system and restarting your PC.
Settings -> System -> Display -> Graphics -> Advanced graphics settings -> Hardware-accelerated GPU scheduling


- The overlay FPS is lower than the screen refresh rate.

Answer: If vertical synchronisation is enabled globally, disable it for PhasmoTimer (recommended), or use Frame Sync Method: VSync in the PhasmoTimer settings (Misc tab).


- The overlay FPS is significantly higher than the screen refresh rate.

Answer: In the Misc tab, use Frame Sync Method: Sync with DWM (recommended). Alternatively, if you are using Frame Sync Method: VSync, do not disable VSync for PhasmoTimer in the driver settings.


**RU**:
- Я кликаю на окно таймера, а нажатие происходит на окно, находящееся под ним.
Ответ: PhasmoTimer - это полноэкранный прозрачный оверлей, и чтобы вы могли кликать сквозь него, он перестает быть активным окном после первого клика по другому окну (хоть и остается визуально поверх). Так всё и задумано. Если вам нужно снова кликнуть на окно таймера, а не сквозь него, просто нажмите Alt-Tab, чтобы переключиться на оверлей таймера, после этого наведите курсор на окно таймера и кликайте по нему.

- Я не могу выставить точное значение размера окна таймера.
Ответ: зажмите Ctrl и кликните по ползунку. После этого можно ввести точное значение с клавиатуры.

- При запуске OBS и игры таймер визуально лагает.
Ответ: попробуйте изменить настройку "Hardware-accelerated GPU scheduling" в системе и перезагрузить ПК.
Settings -> System -> Display -> Graphics -> Advanced graphics settings -> Hardware-accelerated GPU scheduling

- FPS оверлея меньше, чем частота обновления экрана.
Ответ: если у вас глобально включена вертикальная синхронизация, отключите её для PhasmoTimer (рекомендуется), либо используйте Frame Sync Method: VSync в настройках PhasmoTimer (вкладка Misc).

- FPS оверлея значительно выше, чем частота обновления экрана.
Ответ: во вкладке Misc используйте Frame Sync Method: Sync with DWM (рекомендуется). Либо если используете Frame Sync Method: VSync, то не отключайте в настройках драйвера VSync для PhasmoTimer.