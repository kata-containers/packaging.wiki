This pages summarises the state of native distro packaging for Kata Containers (originally from https://github.com/kata-containers/packaging/issues/6).

Please update!

# Status

| Distro     | Status                 | Contacts                     | Details | Info |
|------------|------------------------|------------------------------|---------|------|
| CentOS     | 🚫 (blocked)            |                             | Blocked on RHEL packaging | |
| ClearLinux | :heavy_check_mark: (complete)| [bryteise]                   | | [GitHub](https://github.com/clearlinux-pkgs?utf8=%E2%9C%93&q=kata&type=&language=) |
| Debian     | :question:              | ?                           | [Need Debian packager and Debian Developer sponsor](#debian-packaging) | |
| EulerOS    | 🚫 (blocked)            | [liangchenye]? | Blocked on CentOS packaging | |
| Fedora     | 🚧 (in progress)        | [jcvenegas], [lsm5], [c3d]  | | [RedHat bugzilla](https://bugzilla.redhat.com/show_bug.cgi?id=1590425) <br> [Fedora status](https://fedoraproject.org/PackageReviewStatus/NEW.html) <br> [Fedora copr](https://copr.fedorainfracloud.org/coprs/jcvenegas/kata/) |
| RHEL       | 🚫 (blocked)            |  [fatherlinux], [mrguitar]  | Waiting outcome of Fedora packaging | |
| openSUSE   | :heavy_check_mark: (complete) | [rhafer], [flavio]          | Experimental packages available in Tumbleweed | [openSUSE package](https://software.opensuse.org/package/katacontainers) |
| Ubuntu     | :heavy_check_mark: (complete) | [devimc]                    | Snap packaging | [snapcraft package](https://snapcraft.io/kata-containers) |

### Debian packaging

We already use Debian + Ubuntu (DEB) packaging for our OBS packages, for example:

- https://github.com/kata-containers/packaging/tree/master/obs-packaging/runtime

However, to have Kata packages available in Debian's repositories will require more work. If anyone has the skills and time and wishes to volunteer to help out, please let us know! :smile:

[bryteise]: https://github.com/bryteise
[c3d]: https://github.com/c3d
[devimc]: https://github.com/devimc
[fatherlinux]: https://github.com/fatherlinux
[flavio]: https://github.com/flavio
[jcvenegas]: https://github.com/jcvenegas
[liangchenye]: https://github.com/liangchenye
[lsm5]: https://github.com/lsm5
[marcov]: https://github.com/marcov
[rhafer]: https://github.com/rhafer
[mrguitar]: https://github.com/mrguitar
[mssola]: https://github.com/mssola