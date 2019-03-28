
https://kb.fortinet.com/kb/documentLink.do?externalID=FD43883

Technical Note: How to use emac-vlan to share the same VLAN across multiple VDOMs


config system interface
    edit "expo-e-global"
        set vdom "root"
        set interface "port11"
        set vlanid 899
    next
    edit "expo-e-prod"
        set vdom "PRODUCTION"
        set ip 167.98.145.125 255.255.255.248
        set allowaccess ping
        set type emac-vlan
        set interface "expo-e-global"
    next
    edit "expo-e-wifi"
        set vdom "WIFI"
        set ip 167.98.145.124 255.255.255.248
        set allowaccess ping
        set type emac-vlan
        set interface "expo-e-global"
    next
end


