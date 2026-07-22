hxxx@xxx:~/Ironhack/Week3/LM3_01/ce-lab-vpc-public-private-subnets$ aws ec2 describe-route-tables --route-table-ids $PUBLIC_RT
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-08ff479a657179b72",
                    "RouteTableId": "rtb-0f22a32f951dd095f",
                    "SubnetId": "subnet-0c8dda135ac919bfc",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-009f527fb6c38cac1",
                    "RouteTableId": "rtb-0f22a32f951dd095f",
                    "SubnetId": "subnet-0eebf521cbe576996",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0f22a32f951dd095f",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-0eb1f3ccae32b0655",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "public-rt"
                }
            ],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-02859e5bbb127200d",
                    "RouteTableId": "rtb-095c5cd8da9cf096d",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-095c5cd8da9cf096d",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-09a364b310fbf9ee8",
                    "RouteTableId": "rtb-0027c74d5e4050456",
                    "SubnetId": "subnet-0aecf083b4112969d",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0853a610f73c829e2",
                    "RouteTableId": "rtb-0027c74d5e4050456",
                    "SubnetId": "subnet-0eb8a12d4b955c9bb",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0027c74d5e4050456",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "private-rt"
                }
            ],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-069ffe654312fb847",
                    "RouteTableId": "rtb-03e90afa5a5677aef",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-03e90afa5a5677aef",
            "Routes": [
                {
                    "DestinationCidrBlock": "172.31.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-06b16ad9132e1f9c3",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-07f871bea1bffca5f",
            "OwnerId": "203637464233"
        }
    ]
}
(END)



hxxxxx@xxx:~/Ironhack/Week3/LM3_01/ce-lab-vpc-public-private-subnets$ aws ec2 describe-route-tables --route-table-ids $PRIVATE_RT
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-009f527fb6c38cac1",
                    "RouteTableId": "rtb-0f22a32f951dd095f",
                    "SubnetId": "subnet-0eebf521cbe576996",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-08ff479a657179b72",
                    "RouteTableId": "rtb-0f22a32f951dd095f",
                    "SubnetId": "subnet-0c8dda135ac919bfc",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0f22a32f951dd095f",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-0eb1f3ccae32b0655",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "public-rt"
                }
            ],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-02859e5bbb127200d",
                    "RouteTableId": "rtb-095c5cd8da9cf096d",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-095c5cd8da9cf096d",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-09a364b310fbf9ee8",
                    "RouteTableId": "rtb-0027c74d5e4050456",
                    "SubnetId": "subnet-0aecf083b4112969d",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0853a610f73c829e2",
                    "RouteTableId": "rtb-0027c74d5e4050456",
                    "SubnetId": "subnet-0eb8a12d4b955c9bb",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0027c74d5e4050456",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "private-rt"
                }
            ],
            "VpcId": "vpc-033aba08917c3865a",
            "OwnerId": "203637464233"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-069ffe654312fb847",
                    "RouteTableId": "rtb-03e90afa5a5677aef",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-03e90afa5a5677aef",
            "Routes": [
                {
                    "DestinationCidrBlock": "172.31.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-06b16ad9132e1f9c3",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-07f871bea1bffca5f",
            "OwnerId": "203637464233"
        }
    ]
}
(END)
