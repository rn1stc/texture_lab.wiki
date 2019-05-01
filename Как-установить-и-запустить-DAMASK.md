## Введение
На настоящий момент возможна установка програмного кода DAMASK на операционные системы семейства Linux и MacOS. Хотя, никакоих особых навыков для установки не требуется, необходимо иметь базовые знания по работе с терминалом, запуском и компиляцией программ. В интернете огромное количество разных самоучителей по этой тематике, например можно начать с вот [этого.](http://profhelp.com.ua/articles/%D1%82%D0%B5%D1%80%D0%BC%D0%B8%D0%BD%D0%B0%D0%BB-linux-%D0%B4%D0%BB%D1%8F-%D0%BD%D0%B0%D1%87%D0%B8%D0%BD%D0%B0%D1%8E%D1%89%D0%B8%D1%85) 

В статье рассматривается установка DAMASK версии 2.0.3 на Ubuntu 18.04, как наиболее популярную и простую в освоении и установке операционную систему. Установка для других операционных систем ничем принципиально не отличается, кроме, вероятно, другого пакетного менеджера.
## Установка служебных программ
Для начала, необходимо установить компиляторы:

`sudo apt-get install gfortran g++ gcc cmake m4`

Далее, устанавливаем различные модули Python

`sudo apt-get install python-numpy python-scipy python3-numpy python3-scipy python-vtk6 python3-vtk7`

Для дальнейшей визуализации результатов расчета можно установить ParaView

`sudo apt-get install paraview`

Для численного решения граничных задач в спектральном решателе надо установить PETSc (читается как ПЭТ-си). Для этого скачаем дистрибутив с сайта разработчика https://www.mcs.anl.gov/petsc/download/index.html
Для DAMASK 2.0.3 необходим PETSc версии 3.10.x. Разархивируем дистрибутив в любую удобную директорию, например Home (`/home/$USER/petsc-3.10.5`). И скомпилируем его из этой папки коммандой
```
`./configure     --with-fc=gfortran --with-cc=gcc --with-cxx=g++     --download-mpich  --download-cmake    --download-fftw  --download-pnetcdf   --download-hdf5     --download-fblaslapack     --download-chaco      --download-exodusii     --download-hypre     --download-metis     --download-ml     --download-mumps     --download-netcdf     --download-parmetis     --download-scalapack     --download-suitesparse     --download-superlu     --download-superlu_dist     --download-triangle     --download-zlib     --with-cxx-dialect=C++11     --with-c2html=0     --with-debugging=0     --with-ssl=0     --with-x=0     COPTFLAGS="-O3 -xHost -no-prec-div" CXXOPTFLAGS="-O3 -xHost -no-prec-div" FOPTFLAGS="-O3 -xHost -no-prec-div"     PETSC_ARCH=gfortran PETSC_DIR=`pwd``
```
