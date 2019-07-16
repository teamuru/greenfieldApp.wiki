Welcome to the greenfieldApp wiki!

__tests__/redux
actionCreators.test.js
// FIXME: import * as action from '../../actions/TodoActions'
// import * as types from '../../constants/ActionTypes'

//  TODO: fix this test once the action is created
// describe("product actions", () => {
//   it("should create an action to return the current action.id", () => {
//     const product = "some product.id";
//     const expectedAction = {
//       type: types.CHANGE_PRODUCT,
//       currentProduct: action.id
//     };
//     // TODO: import in productReducer
//     expect(action.productReducer(product)).toEqual(expectedAction);
//   });
// });


export default manageReviews;`

reducers.test.js
`import reducer from "../../client/src/reducers/productReducer";
// TODO: import in actions
// from example:
// import * as types from '../../constants/ActionTypes'

describe("product reducer", () => {
  it("should return the initial state", () => {
    expect(reducer(undefined, {})).toEqual([
      {
        currentProduct: null
      }
    ]);
  });
});`
