# Тестовый проект

## Общие сведения и назначение

Проект представляет собой заготовку для рабочих проектов и содержит минимально необходимое количество файлов для демонстрации возможностей, в том числе:

* один исходный файл для синтеза `top.sv`;
* один исходный файл для тестбенча `top_tb.sv`;
* три сборочных варианта (по именам отладочных плат).

## Обзор сборочного сценария

### Корневой файл сборочной системы

Сборка проекта начинается с чтения файла `SConstruct`. Файл состоит из четырёх смысловых фрагментов. 

Первый описывает справку по использованию. Вывод справки осуществляется с помощью ключа командной строки `-h`, при указании которого никаких действий кроме вывода справки не производится.

```python
    1.  import os
    2.  import sys
    3. 
    4.  sys.dont_write_bytecode = True
    5. 
    6.  #-------------------------------------------------------------------------------
    7.  #
    8.  #    Help info
    9.  #
    10. help_info ="""
    11. ********************************************************************************     
    12.     Available variants:
    13.     ~~~~~~~~~~~~~~~~~~~
    14.         ac701 (default)
    15.         7a35t
    16.         7a50t
    17.      
    18.     Usage:
    19.     ~~~~~  
    20.     scons [variant=<[path/]name>] [targets]
    21. """
    22. 
    23. Help(help_info)
```

Второй фрагмент относится к созданию и предварительной настройке сборочного окружения (более подробно см. [Сборочное окружение](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%A1%D0%B1%D0%BE%D1%80%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-construction-environment)). 

```python
    1.  #-------------------------------------------------------------------------------
    2.  #
    3.  #    Environment
    4.  #
    5.  MENTOR = os.environ['MENTOR']
    6. 
    7.  envx = Environment() #( tools = {} )
    8. 
    9.  envx['ENV']['PATH']    = os.environ['PATH']
    10. envx['ENV']['CAD']     = os.environ['CAD']
    11. envx['ENV']['DISPLAY'] = os.environ['DISPLAY']
    12. envx['ENV']['HOME']    = os.environ['HOME']
    13. envx['QUESTABIN']      = os.path.join(MENTOR, 'questa', 'questasim', 'bin')
    14. envx['QUESTASIM']      = os.path.join(MENTOR, 'questa.sh')
```

Здесь создаётся сборочное окружение, и в нём создаются необходимые переменные. `envx['ENV']` являет собой так называемое исполнительное окружение — набор переменных окружения, передаваемых процессам, в которых запускаются внешние инструменты. В это исполнительное окружение копируются значения некоторых переменных окружения операционной системы (строки 9..12). Они необходимы для запуска и правильной работы внешних инструментов, в частности, симулятора.

Переменные сборочного окружения `QUESTABIN` и `QUESTASIM` служат для запуска симулятора, более подробно см. [Tool 'questa'](https://github.com/fpga-lib/site_scons/wiki/Reference#environment-variables-1).

Третий фрагмент обслуживает сборочные варианты (см. [Сборочный вариант](https://github.com/fpga-lib/site_scons/wiki/Build-Variants)). Производится анализ аргумента командной строки `variant`, если таковой не был указан, то используется значение по умолчанию `ac701`. Далее проверяется, что такой вариант существует (строка 15) и в случае успеха ему передаётся управление с экспортом сборочного окружения (строка 20). Путь сборочного варианта может состоять не только из имени, но и быть иерархическим, это необходимо, когда сборочный вариант находится не непосредственно в `src/cfg`, а по пути с большей вложенностью.

```python
    1.  #-------------------------------------------------------------------------------
    2.  #
    3.  #    Variant management
    4.  #
    5.  variant = ARGUMENTS.get('variant', 'ac701')
    6. 
    7.  variant_name = variant.split(os.sep)[-1]
    8. 
    9.  print_info('*'*80)
    10. print_info(' '*27 + 'build variant: ' + variant_name)
    11. print_info('*'*80 + '\n')
    12. 
    13. variant_path = os.path.join('src', 'cfg', variant, variant_name + '.scons')
    14. 
    15. if not os.path.exists(variant_path):
    16.     print_error('\nError: unsupported variant: ' + variant)
    17.     print(help_info)
    18.     sys.exit(-3)
    19. 
    20. SConscript(variant_path, exports='envx')
```

Последний фрагмент служит для целей отладки: 

```python
    1. #-------------------------------------------------------------------------------
    2. if 'dump' in ARGUMENTS:
    3.     env_key = ARGUMENTS[ 'dump' ]
    4.     if env_key == 'env':
    5.         print( envx.Dump() )
    6.     else:
    7.         print( envx.Dump(key = env_key) )
    8. #-------------------------------------------------------------------------------
```

Он позволяет выводить значения переменных сборочного окружения. Использование:

```
scons -s <target> dump=env
```

Это выведет на экран все переменные сборочного окружения. Если нужно получить вывод какой-то конкретной переменной, то вместо `env` следует указать её название:

```
scons -s <target> dump=DEVICE
```

### Скрипт сборочного варианта

Внутри сборочного варианта находится скрипт сборки `<variant-name>.scons`, который собственно и описывает сценарии сборки. Настоящий пример предлагает три варианта (по именам отладочных плат):

* ac701;
* 7a35t;
* 7a50t.

Скрипт так же состоит из нескольких логических фрагментов. Скрипт использует ряд служебных функций и переменных сборочного окружения, их описание приведено в [справочном разделе системы сборки](https://github.com/fpga-lib/site_scons/wiki/Reference).

### Конфигурационная информация

```python
    1. #-------------------------------------------------------------------------------
    2. #
    3. #    Configuration
    4. #
    5. cfg  = import_config('main.yml')
    6. dirs = import_config('dirpath.yml')
```

Здесь производится чтение двух конфигурационных файлов. В результате получаются два объекта (классы языка `Python`), содержащие конфигурационные параметры, описанные в файлах. Нотация работы с этими объектами простая, например: 

```python
env['SRC_PATH'] = dirs.SRC
```

### Зависимости

Описание зависимостей состоит из подготовки списков исходных файлов и формирования списков зависимостей для сборки различных целей.

```python
    1.  #-------------------------------------------------------------------------------
    2.  #
    3.  #    Sources
    4.  #
    5.  src_syn        = read_sources('src_syn.yml')
    6.  src_sim        = read_sources('src_sim.yml')
    7.  ip             = read_sources('ip.yml')
    8.  xdc            = read_sources('xdc.yml')
    9.  xpr_hook       = read_sources('xpr_hook.yml')
    10. 
    11. syn_deps       = src_syn + xdc
    12. hdl_param_deps = 'main.yml clk.yml'
    13. xpr_deps       = 'src_syn.yml xdc.yml'.split() + xpr_hook
```

Функция `read_sources()` возвращает список строк с абсолютными путями файлов, перечисленных в соответствующем конфигурационном файле. Дополнительные списки зависимостей сформированы для сборки определённых целей. В частности, `syn_deps` (строка 11) определяет зависимости для синтеза проекта, `hdl_param_deps` (строка 12) — зависимости для генерирования заголовочного файла с параметрами для HDL, а `xpr_deps` (строка 13) — для создания проекта САПР `Vivado`, куда входят список исходных HDL файлов, список файлов констрейнов и список вспомогательных `Tcl` скприптов (хуков), запускаемых в процессе исполнения скрипта, создающего проект САПР `Vivado`.

### Сборочное окружение

Описание работы со [сборочным окружением](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%A1%D0%B1%D0%BE%D1%80%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-construction-environment) начинается с импортирования окружения из головного скрипта (строка 5):

```python
    1. #-------------------------------------------------------------------------------
    2. #
    3. #    Environment
    4. #
    5.  Import('envx')
    6. 
    7.  envx.Tool('vivado')
    8.  envx.Tool('questa')
    9. 
    10. envx['VIVADO_PROJECT_NAME'] = cfg.PROJECT_NAME
    11. envx['TOP_NAME']            = cfg.TOP_NAME
    12. envx['TESTBENCH_NAME']      = cfg.TESTBENCH_NAME
    13. envx['DEVICE']              = cfg.DEVICE
    14. 
    15. # path
    16. envx['SETTINGS_SEARCH_PATH'] = [dirs.SETTINGS]                               # dir for settings files (typically *.yml)
    17. envx['INC_PATH']             = [envx['BUILD_SRC_PATH']] + get_dirs(src_syn)
    18. envx['SIM_INC_PATH']         = envx['INC_PATH']
    19. 
    20. envx.Append(VLOG_FLAGS = ' -O5 -timescale=1ns/1ps')
    21. envx.Append(VOPT_FLAGS = ' -O5 -L wlib -L unifast_ver -L unisims_ver -L unimacro_ver -L secureip -L xpmlib -L ipsimlib')
    22. 
    23. # user-defined parameters
    24. envx.Append(USER_DEFINED_PARAMS = {'ROOT_DIR'      : envx['ROOT_PATH']})
    25. envx.Append(USER_DEFINED_PARAMS = {'CFG_DIR'       : envx['CFG_PATH']})
    26. envx.Append(USER_DEFINED_PARAMS = {'BUILD_SRC_DIR' : envx['BUILD_SRC_PATH']})
```

Далее подключаются [инструменты](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#tools) для поддержки сборки целей для синтезатора и симулятора (строки 7 и 8 соответственно). Инструменты содержат код [билдеров](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#builders), [псевдобилдеров](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%9F%D1%81%D0%B5%D0%B2%D0%B4%D0%BE%D0%B1%D0%B8%D0%BB%D0%B4%D0%B5%D1%80%D1%8B) и других необходимых средств, обеспечивающих поддержку сборки целей по зависимостям.

После этого вносятся изменения в переменные СО, значения которых должны отличаться от значений по умолчанию. Сюда относятся:

* имя проекта (строка 10);
* имя модуля верхнего уровня синтезируемого проекта (строка 11);
* имя модуля тестбенча (строка 12);
* наименование ПЛИС (строка 13).

Полный перечень доступных переменных СО и их значений по умолчанию, предоставляемых инструментами сборки `vivado` и `questa`, можно найти в [справочном разделе системы сборки](https://github.com/fpga-lib/site_scons/wiki/Reference).

Далее следует описание некоторых путей:

* `SETTINGS_SEARCH_PATH`: список путей, где размещаются конфигурационные файлы, необходимые для автоматического построения неявных зависимостей, возникающих при ссылках ну другие конфигурационные файлы (секция `import` в [конфигурационных файлах](https://github.com/fpga-lib/site_scons/wiki/Build-Variants#%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B));
* `INC_PATH` : список путей, где находятся включаемые заголовочные файлы для HDL. Относится к целям синтеза;
* `SIM_INC_PATH` : список путей с включаемыми заголовочными файлами, относится к целям симулятора.

Строки 20 и 21 демонстрируют расширение опций симулятора. При таком использовании переменной СО происходит не присвоение значения, а расширение списка, которым является значение переменной.

Наконец, осуществляется добавление пользовательских параметров в СО, которые необходимы для корректной работы `Tcl` скриптов, запускаемых при сборке различных целей.

### Цели сборки

Это самая объёмная и самая сложная часть скрипта. Сложность заключается в том, что нужно хорошо понимать, какие цели нужны, от чего они зависят, и правильно описать все прямые (через билдеры) и явные (через `Depends()`) зависимости. Логически можно выделить так же несколько фрагментов. 

#### Прямые зависимости

```python
    1.  #-------------------------------------------------------------------------------
    2.  #
    3.  #    Targets
    4.  #
    5. 
    6.  #   scripts
    7.  IP_Create_Scripts  = envx.IpCreateScripts(ip)
    8.  IP_Syn_Scripts     = envx.IpSynScripts(ip)
    9.  IP_Cores           = envx.CreateIps(IP_Create_Scripts)
    10. IP_OOC_Syn         = envx.SynIps(IP_Syn_Scripts, IP_Cores)
    11.                    
    12. IP_SimLib_Scripts  = envx.IpSimLibScripts(IP_Cores)
    13. IP_SimLib          = envx.CompileSimLib(IP_SimLib_Scripts)
    14.                    
    15. #   generated sources
    16. CfgParamsHeader    = envx.CreateCfgParamsHeader(os.path.join(envx['BUILD_SRC_PATH'], 'cfg_params.svh'), hdl_param_deps)
    17. CfgParamsTcl       = envx.CreateCfgParamsTcl(os.path.join(envx['BUILD_SRC_PATH'], 'cfg_params.tcl'), 'params.yml')
    18.                    
    19. #   main targets
    20. WLib               = envx.CompileWorkLib(src_syn + src_sim)
    21. VivadoProject      = envx.CreateVivadoProject(xpr_deps , IP_Cores)
    22. SynthVivadoProject = envx.LaunchSynthVivadoProject(VivadoProject, syn_deps)
    23. ImplVivadoProject  = envx.LaunchImplVivadoProject(SynthVivadoProject)
    24. 
    25. #   launch tools
    26. LaunchQuestaGui    = envx.LaunchQuestaGui()
    27. LaunchQuestaRun    = envx.LaunchQuestaRun()
    28. OpenVivadoProject  = envx.LaunchOpenVivadoProject(VivadoProject)
```

Технически тут всё просто: цель — это результат работы вызова билдера, точнее, псевдобилдера (в этом скрипте вызываются только они, причина описана в подразделе [Псевдобилдеры](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%9F%D1%81%D0%B5%D0%B2%D0%B4%D0%BE%D0%B1%D0%B8%D0%BB%D0%B4%D0%B5%D1%80%D1%8B)).

Первые две цели (строки 7 и 8) — генерирование `Tcl` скриптов для создания и синтеза IP ядер. Следующие две (строки 9 и 10) — цели создания и синтеза самих IP ядер. Смысл разделить процесс создания скрипта от процесса его выполнения в том, чтобы облегчить отладку настроек IP ядер: можно оперативно менять параметры проекта, быстро пересоздавать скрипты и инспектировать их содержимое на предмет правильности параметров, передаваемых через скрипт инструменту синтеза.

Строки 12 и 13 описывают цели для создания библиотеки симуляционных моделей IP ядер.

Следующий фрагмент (строки 16 и 17) касается генерируемых файлов HDL и `Tcl`. HDL — это как правило заголовочные файлы, которые включаются в исходные, а `Tcl` — для передачи параметров в `Tcl` скрипты. В качестве зависимостей для них указываются конфигурационные файлы с параметрами. В данном примере генерируется по одному файлу каждого типа. Тут никаких ограничений нет: таких файлов может быть произвольное количество, их местоположение и имена могут также быть любыми. В данном случае будут сгенерированы два файла: `cfg_params.svh` и `cfg_params.tcl`, оба в директории, заданной переменной сборочного окружения `BUILD_SRC_PATH`.

Основные цели — компиляция рабочей библиотеки симулятора, создание проекта САПР FPGA, синтез проекта и имплементация (размещение и разводка синтезированного нетлиста) (строки 20..23).

И, наконец, мнимые цели запуска внешних инструментов (строки 26..28). Эти цели не имеют реального файлового объекта, они представляют собой действия. Смысл оформлять действия в виде целей в том, что при этом появляется возможность связать действие с зависимостями, что позволяет автоматически производить все необходимые предварительные операции (сборка промежуточных целей — "пререквизитов").

#### Явные зависимости

```python
    1. #   explicit dependencies and directives
    2.  Depends(WLib,               [IP_SimLib, CfgParamsHeader])
    3.  Depends(LaunchQuestaRun,    WLib)
    4.  Depends(VivadoProject,      [CfgParamsTcl])
    5.  Depends(SynthVivadoProject, [CfgParamsHeader])
    6.  Depends(OpenVivadoProject,  [IP_OOC_Syn, CfgParamsHeader])
    7. 
    8.  if not 'prj' in COMMAND_LINE_TARGETS: 
    9.      Requires(VivadoProject, IP_OOC_Syn) 
    10. 
    11. envx.AlwaysBuild(WLib)
    12. envx.AlwaysBuild(LaunchQuestaGui)
    13. 
    14. Default(WLib)
    15. all = [WLib, ImplVivadoProject]
```

Здесь указаны непосредственные связи (строки 2..6) между целями и зависимостями для случаев, когда это невозможно или неудобно делать через прямые зависимости. В частности, генерируемые заголовочные файлы как сущность исходно не существуют, поэтому нет возможности включить их в список неявных зависимостей, которые строит сканер билдера, вследствие чего могут возникать ошибки при сборке, т.к. такой файл просто не создаётся при запуске, например, цели синтеза или открытия проекта. Для корректной работы сценария все такие (сгенерированные) файлы необходимо включить в явные зависимости ко всем целям, которые от них зависят.

Интересный случай представляет собой фрагмент в строках 8 и 9: здесь используется условное установление связи. Суть в следующем: при разработке сценария сборки была поставлена задача добиться такого поведения, при котором с одной стороны не делается лишней работы, с другой — вся необходимая подготовительная работа должна быть выполнена до запуска сборки указанной цели.

В частности, при сборке цели `VivadoProject` нужно создать IP ядра, но не синтезировать их (это занимает заметное время и не является необходимым для создания проекта). В то же время при запуске цели `OpenVivadoProject` хочется иметь все IP ядра уже синтезированными, чтобы после запуска GUI CAПР `Vivado` можно было сразу приступить с синтезу проекта, не предваряя это синтезом IP ядер (в список сообщений добавляются предупреждения от синтеза IP ядер, что загромождает этот список и осложняет анализ предупреждений от собственно синтеза проекта). Поэтому цель `OpenVivadoProject` имеет зависимость от списка синтезированных IP ядер (`IP_OOC_Syn`).

Если поставить цели `OpenVivadoProject` зависимость от цели `VivadoProject`, что кажется логичным, то при запуске цели `OpenVivadoProject` это приводит к тому, что `SCons`, запуская сборку независимых целей параллельно, инициирует процесс создания проекта САПР одновременно с синтезом IP ядер. Это порождает появление ряда предупреждений — очевидно, при создании проекта, когда происходит подключение IP ядер, возникает коллизия на доступ к файлам IP ядер, которые в этот момент находятся в процессе синтеза. Поэтому для этих двух процессов необходимо выстраивать очерёдность исполнения.

Решение состоит в том, что когда указанная цель не является проектом САПР FPGA, указать order-only зависимость между целью `VivadoProject` и списком синтезированных IP ядер. Это вынудит `SCons` не запускать создание проекта до того момента, пока не будут синтезированы IP ядра. В то же время, если целью сборки был указан проект САПР FPGA, то такой зависимости не образуется и проект создаётся без синтеза IP ядер, что и требовалось. 

Строки 11, 12 указывают `SCons` цели, которые должны собираться безусловно, не важно, изменились зависимости или нет, далее (строка 14) задаётся цель по умолчанию (в данном случае это компиляция рабочей библиотеки симулятора, эта цель выбрана потому, что она на практике запускается чаще других). 

Цели можно объединять в списки (строка 15), это удобно, когда надо запустить на сборку несколько разных целей одновременно.

#### Псевдонимы целей

В скрипте сборочных сценариев имена целей как правило являются длинными и подробными для устранения конфликтов имён и самодокументированности кода. Это оказывается неудобным при указании наименования цели при запуске `SCons`. Для решения этой проблемы предназначены псевдонимы целей:

```python
    1. #-------------------------------------------------------------------------------
    2. #
    3. #    Target Aliases
    4. #
    5.  envx.Alias('ipcs',       IP_Create_Scripts)
    6.  envx.Alias('ipss',       IP_Syn_Scripts)
    7.  envx.Alias('ip_cores',   IP_Cores)
    8.  envx.Alias('ip_ooc',     IP_OOC_Syn)
    9.                          
    10. envx.Alias('ip_sls',     IP_SimLib_Scripts)
    11. envx.Alias('simlib',     IP_SimLib)
    12. envx.Alias('cparam',     CfgParamsHeader)
    13. envx.Alias('cparam-tcl', [CfgParamsTcl])
    14. envx.Alias('wlib',       WLib)
    15. envx.Alias('qs_gui',     LaunchQuestaGui)
    16. envx.Alias('qs_run',     LaunchQuestaRun)
    17. 
    18. envx.Alias('prj',        VivadoProject)
    19. envx.Alias('prjsyn',     SynthVivadoProject)
    20. envx.Alias('prjimpl',    ImplVivadoProject)
    21. envx.Alias('prjopen',    OpenVivadoProject)
    22. 
    23. envx.Alias('all',        all)
```
Теперь достаточно указать короткое имя в командной строке вызова `SCons`, и требуемая цель будет запущена на сборку.

### Справка

При обилии разнообразных целей становится затруднительным помнить, какие из них доступны и какие у них псевдонимы. Для облегчения этой задачи скрипт содержит справочное сообщение, которое можно вызвать, указав в командной строке запуска `SCons` ключ `-h`. Код сообщения приведён ниже.

```python
    1.  #-------------------------------------------------------------------------------
    2.  #
    3.  #    Info
    4.  #
    5.  Help("""
    6.      Variant '%s' available targets:
    7.      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    8.          ipcs       : IP Create Scripts
    9.          ipss       : IP Synthesize Scripts
    10.         ip_cores   : Create IPs
    11.         ip_ooc     : Create IP design checkpoints by sythisizing of 'xci's
    12. 
    13.         ip_sls     : IP SimLib Scripts
    14.         simlib     : IP SimLib (default)
    15.         cparam     : generate parameter headers
    16.         cparam-tcl : generate parameters list Tcl scripts
    17.         wlib       : compile work library (default)
    18.         qs_gui     : launch Questa GUI in destination dir with tool script loaded
    19.         qs_run     : launch simulation run in non-GUI mode
    20. 
    21.         prj        : create Vivado Project
    22.         prjsyn     : synthesize Vivado Project
    23.         prjimpl    : implement Vivado Project
    24.         prjopen    : open Vivado Project in GUI mode
    25. 
    26.         all        : build wlib and prjimpl targets
    27. ********************************************************************************     
    28. """ % os.getcwd().split(os.sep)[-1])
```
 Вид справочного сообщения в консоли:

```
********************************************************************************     
    Available variants:
    ~~~~~~~~~~~~~~~~~~~
        ac701 (default)
        7a35t
        7a50t
     
    Usage:
    ~~~~~  
    scons [variant=<name>] [targets]

    Variant '7a50t' available targets:
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
        ipcs       : IP Create Scripts
        ipss       : IP Synthesize Scripts
        ip_cores   : Create IPs
        ip_ooc     : Create IP design checkpoints by sythisizing of 'xci's

        ip_sls     : IP SimLib Scripts
        simlib     : IP SimLib (default)
        cparam     : generate parameter headers
        cparam-tcl : generate parameters list Tcl scripts
        wlib       : compile work library (default)
        qs_gui     : launch Questa GUI in destination dir with tool script loaded
        qs_run     : launch simulation run in non-GUI mode

        prj        : create Vivado Project
        prjsyn     : synthesize Vivado Project
        prjimpl    : implement Vivado Project
        prjopen    : open Vivado Project in GUI mode

        all        : build wlib and prjimpl targets
********************************************************************************     
```
