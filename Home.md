### Welcome to the 4G-LTE-NSA-Network-with-Mosaic5g wiki!

Access this EURECOM and MOSAIC5G website for more information: 

→ https://gitlab.eurecom.fr/mosaic5g/mosaic5g/-/wikis/tutorials ←

The next figure shows the architecture of the network to be implemented.
![imagen](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/assets/47344280/ee52a210-98aa-40d3-82df-82f4a92daa40)

The first step is to get the mosaic5g repository.

```
git clone http://gitlab.eurecom.fr/mosaic5g/mosaic5g.git
cd mosaic5g/
```
> **CONTENIDO**
> 1. [Preliminary Steps.](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/Preliminary-steps)
> 2. [USRP testing and operation.](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/USRP-testing-and-operation)
> 3. [Install and build the core network (CN).](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/Install-and-build-the-core-network-(CN))
> 4. [Install and build an open radio access network (RAN).](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/Install-and-build-an-open-radio-access-network-(RAN))
> 5. [sysmoUSIM SJS1 SIM card programming.](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/)
> 6. [sysmoISIM SJA2 SIM card programming.](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/)
> 7. [SDN.](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/)


[aqui](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/blob/main/README.md)
[hello](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/blob/main/spgwu.conf)

```
################################################################################
# Licensed to the OpenAirInterface (OAI) Software Alliance under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The OpenAirInterface Software Alliance licenses this file to You under
# the OAI Public License, Version 1.1  (the "License"); you may not use this file
# except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.openairinterface.org/?page_id=698
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#-------------------------------------------------------------------------------
# For more information about the OpenAirInterface (OAI) Software Alliance:
#      contact@openairinterface.org
################################################################################
SPGW-U =
{
    INSTANCE                       = 0;            # 0 is the default
    PID_DIRECTORY                  = "/tmp";     # /var/run is the default

    ITTI_TASKS :
    {
        ITTI_TIMER_SCHED_PARAMS :
        {
            CPU_ID       = 1;
            SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
            SCHED_PRIORITY = 85;
        };
        S1U_SCHED_PARAMS :
        {
            CPU_ID       = 1;
            SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
            SCHED_PRIORITY = 84;
        };
        SX_SCHED_PARAMS :
        {
            CPU_ID       = 1;
            SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
            SCHED_PRIORITY = 84;
        };
        ASYNC_CMD_SCHED_PARAMS :
        {
            CPU_ID       = 1;
            SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
            SCHED_PRIORITY = 84;
        };
    };

    INTERFACES :
    {
        S1U_S12_S4_UP :
        {
            # S-GW binded interface for S1-U communication (GTPV1-U) can be ethernet interface, virtual ethernet interface, we don't advise wireless interfaces
            INTERFACE_NAME         = "lo";  # STRING, interface name, YOUR NETWORK CONFIG HERE
            IPV4_ADDRESS           = "read";                                # STRING, CIDR or read to let app read interface configured IP address
            PORT                   = 2152;          # Default is 2152
            SCHED_PARAMS :
            {
                CPU_ID       = 2;
                SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
                SCHED_PRIORITY = 98;
            };
        };
        SX :
        {
            # S/P-GW binded interface for SX communication
            INTERFACE_NAME         = "lo"; # STRING, interface name
            IPV4_ADDRESS           = "read";                                # STRING, CIDR or read to let app read interface configured IP address
            PORT                   = 8805;                                  # Default is 8805
            SCHED_PARAMS :
            {
                CPU_ID       = 1;
                SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
                SCHED_PRIORITY = 95;
            };
        };
        SGI :
        {
           # No config to set, the software will set the SGi interface to the interface used for the default route.
            INTERFACE_NAME         = "wlp3s0"; # STRING, interface name or "default_gateway"
            IPV4_ADDRESS           = "read";                         # STRING, CIDR or read to let app read interface configured IP address
            SCHED_PARAMS :
            {
                CPU_ID       = 3;
                SCHED_POLICY = "SCHED_FIFO"; # Values in { SCHED_OTHER, SCHED_IDLE, SCHED_BATCH, SCHED_FIFO, SCHED_RR }
                SCHED_PRIORITY = 98;
            };
        };
    };

    PDN_NETWORK_LIST  = (
                      {NETWORK_IPV4 = "12.1.1.0/24"; NETWORK_IPV6 = "2001:1:2::0/64"; SNAT = "yes";},
                      {NETWORK_IPV4 = "12.1.2.0/24"; SNAT = "no";},
                      {NETWORK_IPV4 = "192.169.0.0/24"; SNAT = "no";},
                      {NETWORK_IPV4 = "192.170.0.0/24"; SNAT = "no";},
                      {NETWORK_IPV4 = "192.171.0.0/24"; SNAT = "no";}
                    );

    # IP address of SX of PGW-C (i.e. SXC)		    
    SPGW-C_LIST = (
         {IPV4_ADDRESS="127.0.12.1" ;}
    );
};
```