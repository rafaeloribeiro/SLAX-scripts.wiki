### Welcome to the SLAX-scripts wiki!

1. PR1097297-mitigation-simplified-op-script.slax 
* Script description:   
    Created for the mitigation of [PR1097297](http://prsearch.juniper.net/PR1097297), whose symptom was missing IPv4 routes from one of the routers tables. It is a solved issue but this script shows how to deal with such behaviour.   
    The script checks if one particular IPv4 route has gone missing from one routing-table; if it is found to be missing, then a `clear bgp neighbor` must be executed.   
    This is an "op" script that has to be executed _periodically_!   

* [[Installation]] notes.