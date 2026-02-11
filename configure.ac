# Инициализируем проект: [имя_проекта], [версия], [email_разработчика]
AC_INIT([my_app], [1.0], [your_email@example.com])

# Инициализируем Automake. Флаг 'foreign' означает, что мы не требуем от проекта полного соответствия GNU-стандартам. Кроме этого, Automake рекомендует включать опцию `subdir-objects`, чтобы объектные файлы создавались в тех же поддиректориях, что и их исходники (например, src/main.o будет в src/ директории).
AM_INIT_AUTOMAKE([-Wall -Werror foreign subdir-objects])

# Проверяем наличие компилятора C
AC_PROG_CC

# Указываем Autoconf, чтобы он сгенерировал config.h из config.h.in
# Этот файл будет содержать определения, которые Autoconf найдет в системе
AC_CONFIG_HEADERS([config.h])

# Указываем, какие Makefile's нужно сгенерировать.
# В нашем случае Automake будет генерировать Makefile из Makefile.am
AC_CONFIG_FILES([Makefile])

# Завершаем работу Autoconf и генерируем все файлы
AC_OUTPUT