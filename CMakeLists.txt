project(openssh)

# Automatically escape macros
cmake_policy(SET CMP0005 NEW)

include(darling_exe)

# Apple's search paths (xcconfigs/openssh.xcconfig): the compat directory itself must not be on the path, or its
# getopt.h and others shadow the system headers.
include_directories(BEFORE
	${CMAKE_CURRENT_SOURCE_DIR}/openssh
	${CMAKE_CURRENT_SOURCE_DIR}/openssh/openbsd-compat/include
)

add_compile_definitions(
	__APPLE_LAUNCHD__
	__APPLE_MEMBERSHIP__
	__APPLE_KEYCHAIN__
	# ssh.c refuses to compile ENABLE_PKCS11 with the keychain without it; dlopen_lv() is in libssh
	__APPLE_CLEAR_LV__
	__APPLE_SANDBOX_NAMED_EXTERNAL__
	__APPLE_TMPDIR__
	__APPLE_DISPLAY_VAR__
	#__APPLE_NW_CONNECTION__ # no libnetwork (yet)
	#__APPLE_ENDPOINTSECURITY__ # no EndpointSecurity.framework (yet)
	#__APPLE_FILEVAULT__ # no FileVault in Darling

	# macOS doesn't include ssh-askpass anyways
	# we used to define this, but Apple leaves this unspecified, so we should do the same
	#_PATH_SSH_ASKPASS_DEFAULT="/usr/libexec/ssh-askpass"
)

add_link_options(
	-Wl,-pie
)

set(BASE_LIBS
	Kerberos
	OpenDirectory
	bsm.0
	crypto46
	pam.2
	z
)

set(SSH_LIBS
	openbsd_compat
	libssh
)

set(COMMON_LIBS
	resolv-darwin
	${SSH_LIBS}
	${BASE_LIBS}
)

# Hide warnings
add_compile_options(
	-nostdinc
	-fwrapv
	-Wno-macro-redefined
	-Wno-deprecated-declarations
	-Wno-implicit-function-declaration
	-Wno-incompatible-pointer-types
	-Wno-pointer-sign
	-Wno-visibility
)

set(LIBEXEC_PERMS OWNER_READ OWNER_WRITE OWNER_EXECUTE GROUP_READ GROUP_EXECUTE WORLD_READ WORLD_EXECUTE)

#
# The source lists below follow Apple's OpenSSH.xcodeproj targets of the same
# name (PBXSourcesBuildPhase), so that a source added by Apple shows up here as a
# missing file rather than silently not being built.  The only differences are
# the two Darwin-only sources of Apple's build that Darling cannot use:
# EndpointSecurity/submit-ess-event.c (and dlopen_lv.c, which is in libssh here).
#

#
# libssh
#

add_darling_static_library(libssh FAT SOURCES
 dlopen_lv.c
 openssh/addr.c
 openssh/addrmatch.c
 openssh/atomicio.c
 openssh/authfd.c
 openssh/authfile.c
 openssh/bitmap.c
 openssh/canohost.c
 openssh/chacha.c
 openssh/channels.c
 openssh/cipher-aes.c
 openssh/cipher-chachapoly-libcrypto.c
 openssh/cipher-chachapoly.c
 openssh/cipher.c
 openssh/cleanup.c
 openssh/compat.c
 openssh/dh.c
 openssh/digest-openssl.c
 openssh/dispatch.c
 openssh/dns.c
 openssh/ed25519.c
 openssh/entropy.c
 openssh/fatal.c
 openssh/gss-genr.c
 openssh/hash.c
 openssh/hmac.c
 openssh/hostfile.c
 openssh/kex-names.c
 openssh/kex.c
 openssh/kexc25519.c
 openssh/kexdh.c
 openssh/kexecdh.c
 openssh/kexgen.c
 openssh/kexgex.c
 openssh/kexgexc.c
 openssh/kexgexs.c
 openssh/kexmlkem768x25519.c
 openssh/kexsntrup761x25519.c
 openssh/krl.c
 openssh/log.c
 openssh/mac.c
 openssh/match.c
 openssh/misc-agent.c
 openssh/misc.c
 openssh/moduli.c
 openssh/monitor_fdpass.c
 openssh/msg.c
 openssh/nchan.c
 openssh/packet.c
 openssh/platform-misc.c
 openssh/platform-pledge.c
 openssh/platform-tracing.c
 openssh/poly1305.c
 openssh/readpass.c
 openssh/rijndael.c
 openssh/smult_curve25519_ref.c
 openssh/sntrup761.c
 openssh/ssh-ecdsa-sk.c
 openssh/ssh-ecdsa.c
 openssh/ssh-ed25519-sk.c
 openssh/ssh-ed25519.c
 openssh/ssh-pkcs11.c
 openssh/ssh-rsa.c
 openssh/ssh_api.c
 openssh/sshbuf-getput-basic.c
 openssh/sshbuf-getput-crypto.c
 openssh/sshbuf-io.c
 openssh/sshbuf-misc.c
 openssh/sshbuf.c
 openssh/ssherr.c
 openssh/sshkey.c
 openssh/ttymodes.c
 openssh/uidswap.c
 openssh/umac.c
 openssh/umac128.c
 openssh/utf8.c
 openssh/xmalloc.c
)
set_target_properties(libssh PROPERTIES
	OUTPUT_NAME "ssh"
)

#
# libopenbsd_compat
#

add_darling_static_library(openbsd_compat FAT SOURCES
 openssh/authfd.c
 openssh/authfile.c
 openssh/canohost.c
 openssh/channels.c
 openssh/cipher-aes.c
 openssh/cipher.c
 openssh/compat.c
 openssh/fatal.c
 openssh/hostfile.c
 openssh/match.c
 openssh/moduli.c
 openssh/openbsd-compat/arc4random.c
 openssh/openbsd-compat/arc4random_uniform.c
 openssh/openbsd-compat/base64.c
 openssh/openbsd-compat/basename.c
 openssh/openbsd-compat/bcrypt_pbkdf.c
 openssh/openbsd-compat/bindresvport.c
 openssh/openbsd-compat/blowfish.c
 openssh/openbsd-compat/bsd-asprintf.c
 openssh/openbsd-compat/bsd-closefrom.c
 openssh/openbsd-compat/bsd-cygwin_util.c
 openssh/openbsd-compat/bsd-getentropy.c
 openssh/openbsd-compat/bsd-getpeereid.c
 openssh/openbsd-compat/bsd-misc.c
 openssh/openbsd-compat/bsd-nextstep.c
 openssh/openbsd-compat/bsd-openpty.c
 openssh/openbsd-compat/bsd-poll.c
 openssh/openbsd-compat/bsd-pselect.c
 openssh/openbsd-compat/bsd-setres_id.c
 openssh/openbsd-compat/bsd-signal.c
 openssh/openbsd-compat/bsd-snprintf.c
 openssh/openbsd-compat/bsd-statvfs.c
 openssh/openbsd-compat/bsd-timegm.c
 openssh/openbsd-compat/bsd-waitpid.c
 openssh/openbsd-compat/daemon.c
 openssh/openbsd-compat/dirname.c
 openssh/openbsd-compat/explicit_bzero.c
 openssh/openbsd-compat/fake-rfc2553.c
 openssh/openbsd-compat/fmt_scaled.c
 openssh/openbsd-compat/fnmatch.c
 openssh/openbsd-compat/freezero.c
 openssh/openbsd-compat/getcwd.c
 openssh/openbsd-compat/getgrouplist.c
 openssh/openbsd-compat/getopt_long.c
 openssh/openbsd-compat/getrrsetbyname-ldns.c
 openssh/openbsd-compat/getrrsetbyname.c
 openssh/openbsd-compat/glob.c
 openssh/openbsd-compat/inet_aton.c
 openssh/openbsd-compat/inet_ntoa.c
 openssh/openbsd-compat/inet_ntop.c
 openssh/openbsd-compat/kludge-fd_set.c
 openssh/openbsd-compat/libressl-api-compat.c
 openssh/openbsd-compat/md5.c
 openssh/openbsd-compat/mktemp.c
 openssh/openbsd-compat/openssl-compat.c
 openssh/openbsd-compat/port-aix.c
 openssh/openbsd-compat/port-irix.c
 openssh/openbsd-compat/port-linux.c
 openssh/openbsd-compat/port-net.c
 openssh/openbsd-compat/port-prngd.c
 openssh/openbsd-compat/port-solaris.c
 openssh/openbsd-compat/port-uw.c
 openssh/openbsd-compat/readpassphrase.c
 openssh/openbsd-compat/reallocarray.c
 openssh/openbsd-compat/recallocarray.c
 openssh/openbsd-compat/rresvport.c
 openssh/openbsd-compat/setenv.c
 openssh/openbsd-compat/setproctitle.c
 openssh/openbsd-compat/sha1.c
 openssh/openbsd-compat/sha2.c
 openssh/openbsd-compat/sigact.c
 openssh/openbsd-compat/strlcat.c
 openssh/openbsd-compat/strlcpy.c
 openssh/openbsd-compat/strmode.c
 openssh/openbsd-compat/strnlen.c
 openssh/openbsd-compat/strptime.c
 openssh/openbsd-compat/strsep.c
 openssh/openbsd-compat/strtoll.c
 openssh/openbsd-compat/strtonum.c
 openssh/openbsd-compat/strtoul.c
 openssh/openbsd-compat/strtoull.c
 openssh/openbsd-compat/timingsafe_bcmp.c
 openssh/openbsd-compat/vis.c
 openssh/openbsd-compat/xcrypt.c
)

#
# ssh (executable)
#

add_darling_executable(ssh
 openssh/clientloop.c
 openssh/keychain.m
 openssh/mux.c
 openssh/platform-pledge.c
 openssh/readconf.c
 openssh/ssh-sk-client.c
 openssh/ssh.c
 openssh/sshconnect.c
 openssh/sshconnect2.c
 openssh/sshtty.c
)

target_link_libraries(ssh
	#libnetwork # missing
	Security
	objc
	${COMMON_LIBS}

	# not in Xcode build files, but necessary
	Foundation
)

#
# sshd (executable, the privileged listener)
#

add_darling_executable(sshd
 apple-what.c
 openssh/auth2-methods.c
 openssh/authfd.c
 openssh/canohost.c
 openssh/compat.c
 openssh/dns.c
 openssh/fatal.c
 openssh/groupaccess.c
 openssh/platform-listen.c
 openssh/servconf.c
 openssh/srclimit.c
 openssh/ssh-sk-client.c
 openssh/sshd.c
 openssh/sshpty.c
 openssh/utf8.c
)

target_link_libraries(sshd
	${COMMON_LIBS}
)

#
# sshd-auth (executable, the authentication process sshd-session re-execs)
#

add_darling_executable(sshd-auth
 apple-what.c
 openssh/audit-bsm.c
 openssh/audit.c
 openssh/auth-bsdauth.c
 openssh/auth-krb5.c
 openssh/auth-options.c
 openssh/auth-pam.c
 openssh/auth-passwd.c
 openssh/auth-rhosts.c
 openssh/auth-shadow.c
 openssh/auth-sia.c
 openssh/auth.c
 openssh/auth2-chall.c
 openssh/auth2-gss.c
 openssh/auth2-hostbased.c
 openssh/auth2-kbdint.c
 openssh/auth2-methods.c
 openssh/auth2-none.c
 openssh/auth2-passwd.c
 openssh/auth2-pubkey.c
 openssh/auth2-pubkeyfile.c
 openssh/auth2.c
 openssh/groupaccess.c
 openssh/gss-serv-krb5.c
 openssh/gss-serv.c
 openssh/kexgexs.c
 openssh/loginrec.c
 openssh/monitor_wrap.c
 openssh/openbsd-compat/arc4random_uniform.c
 openssh/openbsd-compat/bsd-getentropy.c
 openssh/openbsd-compat/bsd-timegm.c
 openssh/platform.c
 openssh/progressmeter.c
 openssh/sandbox-darwin.c
 openssh/sandbox-null.c
 openssh/servconf.c
 openssh/serverloop.c
 openssh/session.c
 openssh/sftp-common.c
 openssh/sftp-realpath.c
 openssh/sftp-server.c
 openssh/ssh-sk-client.c
 openssh/sshd-auth.c
 openssh/sshlogin.c
 openssh/sshpty.c
)

target_link_libraries(sshd-auth
	${COMMON_LIBS}
)

#
# sshd-session (executable, the per-connection process sshd re-execs)
#

add_darling_executable(sshd-session
 apple-what.c
 openssh/audit-bsm.c
 openssh/audit.c
 openssh/auth-bsdauth.c
 openssh/auth-krb5.c
 openssh/auth-options.c
 openssh/auth-pam.c
 openssh/auth-passwd.c
 openssh/auth-rhosts.c
 openssh/auth-shadow.c
 openssh/auth-sia.c
 openssh/auth.c
 openssh/auth2-chall.c
 openssh/auth2-gss.c
 openssh/auth2-hostbased.c
 openssh/auth2-kbdint.c
 openssh/auth2-methods.c
 openssh/auth2-none.c
 openssh/auth2-passwd.c
 openssh/auth2-pubkey.c
 openssh/auth2-pubkeyfile.c
 openssh/auth2.c
 openssh/groupaccess.c
 openssh/gss-serv-krb5.c
 openssh/gss-serv.c
 openssh/kexgexs.c
 openssh/loginrec.c
 openssh/monitor.c
 openssh/monitor_wrap.c
 openssh/openbsd-compat/arc4random_uniform.c
 openssh/openbsd-compat/bsd-getentropy.c
 openssh/openbsd-compat/bsd-timegm.c
 openssh/platform-listen.c
 openssh/platform.c
 openssh/progressmeter.c
 openssh/servconf.c
 openssh/serverloop.c
 openssh/session.c
 openssh/sftp-common.c
 openssh/sftp-realpath.c
 openssh/sftp-server.c
 openssh/ssh-sk-client.c
 openssh/sshd-session.c
 openssh/sshlogin.c
 openssh/sshpty.c
)

target_link_libraries(sshd-session
	${COMMON_LIBS}
)

#
# scp
#

add_darling_executable(scp
 openssh/progressmeter.c
 openssh/scp.c
 openssh/sftp-client.c
 openssh/sftp-common.c
 openssh/sftp-glob.c
)

target_link_libraries(scp
	${COMMON_LIBS}
)

#
# ssh-add
#

add_darling_executable(ssh-add
 openssh/keychain.m
 openssh/ssh-add.c
 openssh/ssh-sk-client.c
)

target_link_libraries(ssh-add
	Security
	objc
	${COMMON_LIBS}

	# again: not in Xcode build files, but necessary
	Foundation
)

#
# ssh-agent
#

add_darling_executable(ssh-agent
 openssh/ssh-agent.c
 openssh/ssh-pkcs11-client.c
 openssh/ssh-sk-client.c
)

target_link_libraries(ssh-agent
	${COMMON_LIBS}
)

#
# ssh-keygen
#

add_darling_executable(ssh-keygen
 openssh/ssh-keygen.c
 openssh/ssh-sk-client.c
 openssh/sshsig.c
)

target_link_libraries(ssh-keygen
	${COMMON_LIBS}
)

#
# ssh-keysign
#

add_darling_executable(ssh-keysign
 openssh/readconf.c
 openssh/ssh-keysign.c
 openssh/ssh-sk-client.c
)

target_link_libraries(ssh-keysign
	${COMMON_LIBS}
)

#
# ssh-pkcs11-helper
#

add_darling_executable(ssh-pkcs11-helper
 openssh/ssh-pkcs11-helper.c
 openssh/ssh-pkcs11.c
 openssh/ssh-sk-client.c
)

target_link_libraries(ssh-pkcs11-helper
	${SSH_LIBS}
	${BASE_LIBS}
)

#
# ssh-sk-helper
#

add_darling_executable(ssh-sk-helper
 openssh/sk-usbhid.c
 openssh/ssh-sk-helper.c
 openssh/ssh-sk.c
)

target_link_libraries(ssh-sk-helper
	${SSH_LIBS}
	${BASE_LIBS}
)

#
# ssh-keyscan
#

add_darling_executable(ssh-keyscan
 openssh/ssh-keyscan.c
 openssh/ssh-sk-client.c
)

target_link_libraries(ssh-keyscan
	${COMMON_LIBS}
)

#
# sftp-server
#

add_darling_executable(sftp-server
 openssh/sftp-common.c
 openssh/sftp-realpath.c
 openssh/sftp-server-main.c
 openssh/sftp-server.c
)

target_link_libraries(sftp-server
	${COMMON_LIBS}
)

#
# sftp
#

add_darling_executable(sftp
 openssh/progressmeter.c
 openssh/sftp-client.c
 openssh/sftp-common.c
 openssh/sftp-glob.c
 openssh/sftp-usergroup.c
 openssh/sftp.c
)

target_link_libraries(sftp
	${COMMON_LIBS}
)

#
# sshd-keygen-wrapper
#
# Apple ships this as a Swift program (sshd-keygen-wrapper/); Darling keeps the
# C one from Apple's OpenSSH-240.40.1, which is still in this tree.
#

add_darling_executable(sshd-keygen-wrapper
	sshd-keygen-wrapper.c
)
target_link_libraries(sshd-keygen-wrapper
	${BASE_LIBS}
)

#
# install everything
#

install(TARGETS ssh DESTINATION libexec/darling/usr/bin)
InstallSymlink("ssh" "${CMAKE_INSTALL_PREFIX}/libexec/darling/usr/bin/slogin")

install(TARGETS sshd DESTINATION libexec/darling/usr/sbin)
install(FILES com.openssh.sshd.plist DESTINATION libexec/darling/System/Library/LaunchDaemons RENAME ssh.plist)
install(FILES pam.d/sshd DESTINATION libexec/darling/private/etc/pam.d)

# sshd re-execs these two by absolute path (pathnames.h: _PATH_SSHD_SESSION,
# _PATH_SSHD_AUTH), so they go to the guest's /usr/libexec.
install(
	TARGETS sshd-session sshd-auth
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(
	FILES
		openssh/ssh_config
		openssh/sshd_config
		openssh/moduli
	DESTINATION
		libexec/darling/private/etc/ssh
)

install(TARGETS scp DESTINATION libexec/darling/usr/bin)

install(TARGETS ssh-add DESTINATION libexec/darling/usr/bin)

install(TARGETS ssh-agent DESTINATION libexec/darling/usr/bin)
install(FILES com.openssh.ssh-agent.plist DESTINATION libexec/darling/System/Library/LaunchAgents)

install(TARGETS ssh-keygen DESTINATION libexec/darling/usr/bin)

install(
	TARGETS ssh-keysign
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(
	TARGETS ssh-pkcs11-helper
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(
	TARGETS ssh-sk-helper
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(TARGETS ssh-keyscan DESTINATION libexec/darling/usr/bin)

install(
	TARGETS sftp-server
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(TARGETS sftp DESTINATION libexec/darling/usr/bin)

install(
	TARGETS sshd-keygen-wrapper
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/libexec
)

install(
	FILES openssh/contrib/ssh-copy-id
	PERMISSIONS ${LIBEXEC_PERMS}
	DESTINATION libexec/darling/usr/bin
)
