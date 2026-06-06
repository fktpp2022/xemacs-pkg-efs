# efs - Treat files on remote systems the same as local files.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-efs VERSION 1.37 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_efs "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME efs
  VERSION 1.37
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base dired
  MAINTAINER "Mike Sperber <sperber@informatik.uni-tuebingen.de>"
  AUTHOR_VERSION 1.24

  ELCS
    efs-defun.elc efs-ovwrt.elc efs-fnh.elc efs-cu.elc efs-netrc.elc
    efs.elc efs-dired.elc efs-report.elc
    efs-cp-p.elc efs-dump.elc
    default-dir.elc efs-auto.elc
    efs-cms.elc efs-cms-knet.elc efs-dos-distinct.elc efs-nos-ve.elc
    efs-gwp.elc efs-kerberos.elc efs-hell.elc efs-ka9q.elc
    efs-mpe.elc efs-mts.elc efs-mvs.elc efs-netware.elc
    efs-pc.elc efs-ti-explorer.elc efs-ti-twenex.elc
    efs-tops-20.elc efs-dl.elc efs-guardian.elc efs-coke.elc
    efs-vms.elc efs-vos.elc efs-plan9.elc efs-ms-unix.elc
    efs-x19.15.elc
    efs-dired-mule.elc

  STANDARD_DOCS
)
