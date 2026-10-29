# Bruno Test Collections for O-RAN SMOS/Interfaces

This is a unified respository for O-RAN defined API tests as [Bruno](https://www.usebruno.com) collections. 

These collections are not complete, and not all APIs are fully tested. They were developed during the 
[NIST SMO Skeleton project](https://www.nist.gov/programs-projects/advanced-security-architectures-next-generation-wireless) to test SMOS and interface implementations. This was only used to test basic
functionality and interoperability between SMOSes developed by different people. Some collections are not fully complete with
respect to error cases, as there are multiple error queries. This repository will be updated when possible as the NIST SMO Skeleton
is updated.

## Usage

The tests are grouped in individual Bruno collections. The collection tests can be run individually or 
via a runnner. This includes using the [Bruno CLI tool](https://docs.usebruno.com/bru-cli/installation) Or 
the Bruno GUI tool. Bruno is required to use these collections, but the test service can be any implementation
of the O-RAN ALLIANCE specified APIs.

As the tools were developed to be used with a specific implementation and deployment, some edits may need to be done before using in your own environment. The biggest is the basic hostname for the target service and port numbers. In some collections these
are stored in environment variables so a single change will update all tests. Or a test can be cloned to start as a template for 
new tests or tests tailored for a specific deployment or implementation.

Some tests include the use of authentication via OAuth 2.0 as specified by the [O-RAN ALLIANCE](https://o-ran.org/). 
Others do not, assuming the authentication will be be handled by midleware or using the service mesh. Or there are different 
environments that either asusme authorization will be handled upstream or will include the OAuth 2 bearer token. 

The Collections are:

1. **basicauth-Bruno-Tests**: Collection of test to an OAuth 2.0 server. Used with [basicAuth](https://github.com/usnistgov/basicauth), assumes the full O-RAN ALLIANCE OAuth 2.0 endpoint, but also includes tests for implementation specific endpoints to manage the service.
2. **R1 Bootstrap**: Tests the O-RAN ALLIANCE specified R1 interface bootstrap API.
3. **SME-Bruno-Tests**: Tests for the [Service Management and Exposure (SME) SMOS](https://specifications.o-ran.org/download?id=1159). This is a subset of tests to the [CAPIF](https://www.3gpp.org/technologies/ct3-exp-fr-apis) APIs specified for use in O-RAN. This does not test all of CAPIF, only the parts implemented for some basic functionality of a SME SMOS.
4. **TEIV-Bruno-Tests**: Tests the APIs specified for the [Topology Exposure & Inventory SMOS](https://specifications.o-ran.org/download?id=1132) as defined by the O-RAN ALLIANCE. This collection attempts to fully test the API, but many tests were not utilized as the NIST SMO Skeleton has limited functionality. 
5. **R1AP DME**: Tests for the [Data Management and Exposure SMOS](https://specifications.o-ran.org/download?id=1159) APIs used for the R1 interface. This is also not fully implemented, as only APIs related to data registration and discovery were implemnted in the NIST SMO Skeleton. 

## Contact Information
Questions about these collections can be sent to [oran-cybersecurity@nist.gov](mailto:oran-cybersecurity@nist.gov). Also see the [Wireless Networks Division](https://www.nist.gov/ctl) Homepage.

## Acknowledgements
The files in this repository is based on work that was funded by the Department of Homeland Security (DHS) Science & Technology Directorate.

## Disclaimer
NIST-developed software is provided by NIST as a public service. You may use, copy and distribute copies of the software in any medium, provided that you keep intact this entire notice. You may improve, modify and create derivative works of the software or any portion of the software, and you may copy and distribute such modifications or works. Modified works should carry a notice stating that you changed the software and should note the date and nature of any such change. Please explicitly acknowledge the National Institute of Standards and Technology as the source of the software.

NIST-developed software is expressly provided "AS IS." NIST MAKES NO WARRANTY OF ANY KIND, EXPRESS, IMPLIED, IN FACT OR ARISING BY OPERATION OF LAW, INCLUDING, WITHOUT LIMITATION, THE IMPLIED WARRANTY OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, NON-INFRINGEMENT AND DATA ACCURACY. NIST NEITHER REPRESENTS NOR WARRANTS THAT THE OPERATION OF THE SOFTWARE WILL BE UNINTERRUPTED OR ERROR-FREE, OR THAT ANY DEFECTS WILL BE CORRECTED. NIST DOES NOT WARRANT OR MAKE ANY REPRESENTATIONS REGARDING THE USE OF THE SOFTWARE OR THE RESULTS THEREOF, INCLUDING BUT NOT LIMITED TO THE CORRECTNESS, ACCURACY, RELIABILITY, OR USEFULNESS OF THE SOFTWARE.

You are solely responsible for determining the appropriateness of using and distributing the software and you assume all risks associated with its use, including but not limited to the risks and costs of program errors, compliance with applicable laws, damage to or loss of data, programs or equipment, and the unavailability or interruption of operation. This software is not intended to be used in any situation where a failure could cause risk of injury or damage to property. The software developed by NIST employees is not subject to copyright protection within the United States.

Certain commercial equipment, instruments, software, or materials, commercial or non-commercial, are identified in this repository in order to specify the experimental procedure adequately. Such identification does not imply
recommendation or endorsement of any product or service by NIST, nor does it imply that the materials or
equipment identified are necessarily the best available for the purpose.