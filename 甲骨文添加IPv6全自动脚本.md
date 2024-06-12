`MAC=$(ip add | grep "link/ether.*brd" | awk -F' ' '{print }')`
`IPv6=$(ip add | grep "inet6.*global" | awk -F' ' '{print }')`
`if [[ ${#IPv6} -lt 5 ]]; then echo "Can't IPv6"; exit 1; fi`

`cp $yamlName /root/`

`cat <<0099 >$yamlName`
`network:`
   `ethernets:`
      `ens3:`
          `dhcp4: true`
          `dhcp6: false`
          `match:`
              `macaddress: $MAC`
          `addresses:`
              `- $IPv6`
          `set-name: $iName`
   `version: 2`
`0099`

`netplan apply`
`sleep 2s`
`ping ipv6.google.com`
`}`

`myOS=$(hostnamectl | sed -n 's_.*System: \(\S*\).*_\1_p')`
`#Ubuntu, Debian`

`if [[ "$myOS" =~ "Ubuntu" ]]; then`
`echo "Ubuntu"`
`Ubuntu_IPv6`
`elif [[ "$myOS" =~ "Debian" ]]; then`
`echo "Debian"`
`Debian_IPv6`
`fi`