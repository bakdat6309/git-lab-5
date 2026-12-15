# Git жұмысы

Қызмет: github. Бұл файл new-branch тармағында қосылды.

Бірінші қадам: master тармағын жариялау.

Екінші қадам: new-branch тармағының коммиттерін тексеру.

### GitHub-та тексеру

Екі тармақты тексеру үшін: `git ls-remote --heads origin master new-branch`.

Тек жаңа коммиттерді көру үшін: `git log --oneline origin/master..origin/new-branch`.
