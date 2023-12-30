#Urls
https://github.com/stellar/soroban-examples/blob/v20.0.0/auth/src/test.rs
https://soroban.stellar.org/docs/basic-tutorials/auth

#AUth - test.rs
<rust>
<pre>
#![cfg(test)]
extern crate std;
use soroban_sdk::{
    symbol_short,
    testutils::{Address as _, AuthorizedFunction, AuthorizedInvocation},
    Address, Env, IntoVal,
};
use crate::{IncrementContract, IncrementContractClient};

#[test]
fn test() {
    let env = Env::default();
    env.mock_all_auths();
    let contract_id = env.register_contract(None, IncrementContract);
    let client = IncrementContractClient::new(&env, &contract_id);
    let user_1 = Address::generate(&env);
    std::println!("user_1 {:#?}", user_1);
    let user_2 = Address::generate(&env);
    std::println!("user_2 {:#?}", user_2);
    assert_eq!(client.increment(&user_1, &5), 5);
// cargo test re-generate the contract. Because of that, the first value returned is "5":
    std::println!("user_2 {:#?}", user_2);
    std::println!("env.auths() {:#?}", env.auths());

/* env.auths()
================
The return value is a vector of authorizations represented by
        tuples of (address, AuthorizedInvocation).
        Struct soroban_sdk::testutils::AuthorizedInvocation
    pub struct AuthorizedInvocation {
    pub function: AuthorizedFunction,
    pub sub_invocations: Vec<AuthorizedInvocation>,
}
Available on crate feature testutils only.Describes an authorized invocation tree
from the perspective of a single address.
The authorized invocation tree for a given address is different from a regular call tree:
it only has nodes for the contract calls that called require_auth[_for_args] for that address.

    env.auths() [
        (
            Contract(CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFCT4), <----address
            AuthorizedInvocation { <-----AuthorizedInvocation
                function: Contract(
                    (
                        Contract(CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM), }
                        Symbol(increment),                                                  }--parameters 
                        Vec(Ok(Address(obj#23)), Ok(U32(5))),                               }
                    ),
                ),
                sub_invocations: [],
            },
        ),
    ]
    Writing test snapshot file for test "test::test" to "test_snapshots/test/test.1.json".
        test test::test ... ok

*/
    // Verify that the user indeed had to authorize a call of `increment` with
    // the expected arguments:



    /*pub fn auths(&self) -> Vec<(Address, AuthorizedInvocation)>
    Available on crate feature testutils only.

        Returns a list of authorization trees that were seen during the last contract or authorized
        host function invocation.
        Use this in tests to verify that the expected authorizations with the expected arguments
        are required.
        The return value is a vector of authorizations represented by
        tuples of (address, AuthorizedInvocation).

     */

        assert_eq!(
        env.auths(),
        std::vec![(
            // Address for which authorization check is performed
            user_1.clone(),
            // Invocation tree that needs to be authorized
            AuthorizedInvocation {
                // Function that is authorized. Can be a contract function or
                // a host function that requires authorization.
                function: AuthorizedFunction::Contract((
                    // Address of the called contract
                    contract_id.clone(),
                    // Name of the called function
                    symbol_short!("increment"),
                    // Arguments used to call `increment` (converted to the env-managed vector via `into_val`)
                    (user_1.clone(), 5_u32).into_val(&env),
                )),
                // The contract doesn't call any other contracts that require
                // authorization,
                sub_invocations: std::vec![]
            }
        )]
    );

    // Do more `increment` calls. It's not necessary to verify authorizations
    // for every one of them as we don't expect the auth logic to change from
    // call to call.
    assert_eq!(client.increment(&user_1, &2), 7);
    assert_eq!(client.increment(&user_2, &1), 1);
    assert_eq!(client.increment(&user_1, &3), 10);
    assert_eq!(client.increment(&user_2, &4), 5);
}