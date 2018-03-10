
=== Eigen ===

[[Eigen | http://eigen.tuxfamily.org]] is a C++ library of template headers for linear algebra, matrix and vector operations, numerical solvers and related algorithms. Eigen is an open source library licensed under MPL2 starting from version 3.1.1. 

<source lang="bash">
cd build_dir
cmake -DCMAKE_INSTALL_PREFIX=$EIGEN3/install $EIGEN3/sources
make install
make check
</source>

;release 
<source lang="bash">
cmake  \
   -DCMAKE_BUILD_TYPE=Release   \
   -DCMAKE_INSTALL_PREFIX=$CGAL/install/  \  
   -DWITH_Eigen3:BOOL=ON   \
   -DEIGEN3_INCLUDE_DIR=$EIGEN3/install/include/eigen3/  \  
   -DWITH_MPFI=ON   \
   -DWITH_NTL=ON   \
   -DWITH_OpenGL=ON  \ 
   -DWITH_ZLIB=ON   \
 $CGAL/CGAL-4.3
</source>

;debug 
<source lang="bash">
cmake \ 
 -DCMAKE_BUILD_TYPE=Debug  \ 
 -DCMAKE_INSTALL_PREFIX=$CGAL/install.debug/  \ 
 -DBUILD_SHARED_LIBS=true  \ 
 -DWITH_EIGEN3=ON  \ 
 -DEIGEN3_INCLUDE_DIR=$Eigen3/install/include/eigen3/ \ 
 -DWITH_MPFI=ON  \ 
 -DWITH_NTL=ON \ 
 -DWITH_OpenGL=ON \ 
 -DWITH_ZLIB=ON \ 
 \# -DWITH_VTK:BOOL=TRUE \ 
 -DVTK_DIR=$VTK/install/lib/vtk-5.10 \ 
$CGAL/source/ \ 

make -j4            
ctest install                                                                                                     </source>
                     
http://www.cgal.org/Manual/latest/doc_html/cgal_manual/Installation/Chapter_main.html#thirdparty:Eigen
3.8   Essential Third Party Libraries                                                                                                                                                                                                        
-> libboost-thread and libboost-system
-> Gmp and Mpfr
