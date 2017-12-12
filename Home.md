
Example of usе Russian (Ukrainian) encoding in C/C++ programs in Windows.
This problem exist only on Win platform because on editing step and running step use different code-pages. Default code-page in win editors 1251 (rus) but console use 866 (rus) or 1125 (ukr).
setlocale (ISO9899-2011 7.11) comvert all output stream into console encoding (input stream remains unchanged).

Пример использования Русской (Украинской) кодировки в С/С++ программах в Windows.
Эта проблема существует только на Win платформах т.к на этапе редактирования и выполнения используются различные кодовые страницы. По умолчанию кодовая страница в Win редакторах 1251 (rus) но консоль использует 866 (rus) или 1125 (ukr).
setlocale преобразует весь выходной поток в консольную кодировку (входной поток остается без изменений).
