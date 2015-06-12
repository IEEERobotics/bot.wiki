To get the Wi-Fi to work properly from the stock image, these changes need to be made   

#####In /etc/network/interfaces
```   
| Change from   | Change to           |
|---------------|---------------------|
| auto wlan0    | allow-hotplug wlan0 |
| auto wlan1    | allow-hotplug wlan1 |

add after iface wlan0 inet static:   
   hostapd /etc/hostapd/hostapd.conf   
```

#####install dnsmasq and hostapd   
```
run:   
   apt-get update    

   apt-get install hostapd dnsmasq 
```

when installing dnsmasq it will ask whether you want to keep the old config file or not, say you want to keep it (n)

<table>
  <tr>
    <th colspan="3">Change Log</th>
  </tr>
  <tr>
    <th>Date</th>
    <th>Author</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>2015-06-09</td>
    <td>Jonathon Powell</td>
    <td>Created page</td>
  </tr>
  <tr>
    <td>2015-06-09</td>
    <td>Kenny Huang</td>
    <td>Edited formatting</td>
  </tr>
</table>