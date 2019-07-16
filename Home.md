Welcome to the greenfieldApp wiki!

__tests__/redux
actionCreators.test.js
`import Redux from "redux";

const manageReviews = reviews => ({
  type: "GET_REVIEWS",
  reviews: reviews
});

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
