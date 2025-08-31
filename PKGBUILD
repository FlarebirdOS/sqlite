pkgname=(sqlite sqlite-tcl sqlite-analyzer lemon sqlite-doc)
pkgbase=sqlite
pkgver=3.50.4
_pkgver=$(printf "%i%.2i%.2i%.2i" ${pkgver//./ })
pkgrel=1
pkgdesc="A C library that implements an SQL database engine"
arch=('x86_64')
url="https://www.sqlite.org/"
license=('LicenseRef-Sqlite')
makedepends=(
    'tcl'
    'readline'
    'zlib')
options=('!emptydirs')
source=(https://www.sqlite.org/2025/sqlite-src-${_pkgver}.zip
    https://sqlite.org/2025/sqlite-doc-${_pkgver}.zip
    sqlite-lemon-system-template.patch)
sha256sums=(b7b4dc060f36053902fb65b344bbbed592e64b2291a26ac06fe77eec097850e9
    f8a03cf461500310c7a785c9d6f86121ac9465601982cdcac6de0c5987dbfc2f
    ce0083835e458236c83d4f74ad398816e29859cd2f940c7aad9080835b50dcec)

prepare() {
    cd ${pkgbase}-src-${_pkgver}

    # Support system-wide template (located at /usr/share/lemon/lempar.c) in lemon.
    patch -Np1 -i ${srcdir}/sqlite-lemon-system-template.patch
}

build() {
    cd ${pkgbase}-src-${_pkgver}

    local configure_args=(
        --disable-static
        --enable-fts{4,5}
        --rtree
        --soname=legacy
        CPPFLAGS="${CPPFLAGS}                     \
            -D SQLITE_ENABLE_COLUMN_METADATA=1    \
            -D SQLITE_ENABLE_UNLOCK_NOTIFY        \
            -D SQLITE_ENABLE_DBSTAT_VTAB=1        \
            -D SQLITE_ENABLE_FTS3_TOKENIZER=1     \
            -D SQLITE_ENABLE_FTS3_PARENTHESIS     \
            -D SQLITE_SECURE_DELETE               \
            -D SQLITE_ENABLE_STMTVTAB             \
            -D SQLITE_ENABLE_STAT4                \
            -D SQLITE_MAX_VARIABLE_NUMBER=250000  \
            -D SQLITE_MAX_EXPR_DEPTH=10000        \
            -D SQLITE_ENABLE_MATH_FUNCTIONS"
        ${configure_options}
    )

    # this uses malloc_usable_size, which is incompatible with fortification level 3
    export CFLAGS="${CFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"
    export CXXFLAGS="${CXXFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"

    ./configure "${configure_args[@]}"

    make

    # build additional tools - broken build: changeset rbu
    make dbdump dbhash dbtotxt index_usage scrub showdb showjournal  \
        showshm showstat4 showwal sqldiff sqlite3_analyzer           \
        sqlite3_checker sqlite3_expert sqlite3_rsync sqltclsh
}

package_sqlite() {
    pkgdesc="A C library that implements an SQL database engine"
    depends=(
        'glibc'
        'readline'
        'zlib'
    )

    cd ${pkgbase}-src-${_pkgver}

    make DESTDIR=${pkgdir} install

    install -m755 dbdump dbhash dbtotxt index_usage scrub showdb showjournal showshm \
        showstat4 showwal sqldiff sqlite3_expert sqlite3_rsync ${pkgdir}/usr/bin/

    # rename to avoid file conflicts
    mv ${pkgdir}/usr/bin/scrub ${pkgdir}/usr/bin/sqlite3_scrub

    # install manpage
    install -m755 -d ${pkgdir}/usr/share/man/man1
    install -m644 sqlite3.1 ${pkgdir}/usr/share/man/man1/

    # split out tcl extension
    _pick sqlitetcl ${pkgdir}/usr/lib64/tcl8.6/sqlite*
}

package_sqlite-tcl() {
    pkgdesc="sqlite Tcl Extension Architecture (TEA)"
    depends=(
        'glibc'
        'sqlite'
        'tcl'
    )

    mv sqlitetcl/* ${pkgdir}

    cd ${pkgbase}-src-${_pkgver}


    install -m755 -d ${pkgdir}/usr/bin
    install -m755 sqlite3_checker sqltclsh ${pkgdir}/usr/bin/

    # install manpage
    install -m755 -d ${pkgdir}/usr/share/man/mann
    install -m644 autoconf/tea/doc/sqlite3.n ${pkgdir}/usr/share/man/mann/

}

package_sqlite-analyzer() {
    pkgdesc="An analysis program for sqlite3 database files"
    depends=(
        'glibc'
        'sqlite'
        'tcl'
    )

    cd ${pkgbase}-src-${_pkgver}

    install -m755 -d ${pkgdir}/usr/bin

    install -m755 sqlite3_analyzer ${pkgdir}/usr/bin/
}

package_lemon() {
    pkgdesc="A parser generator"
    depends=('glibc')

    cd ${pkgbase}-src-${_pkgver}

    # ELF file ('usr/bin/lemon') lacks FULL RELRO, check LDFLAGS. - no fix found so far
    install -Dm755 lemon ${pkgdir}/usr/bin/lemon
    install -Dm644 lempar.c ${pkgdir}/usr/share/lemon/lempar.c

    install -v -m755 -d ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp ${srcdir}/${pkgbase}-doc-${_pkgver}/lemon.html  ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}

package_sqlite-doc() {
    pkgdesc="most of the static HTML files that comprise this website, including all of the SQL Syntax and the C/C++ interface specs and other miscellaneous documentation"

    cd ${pkgbase}-doc-${_pkgver}

    install -v -m755 -d ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}
    cp -R *  ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}

    rm ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}/lemon.html
}
