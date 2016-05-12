unit test 是軟體開發必須做好的事情，但實際上前端開發還沒實踐過ＸＤ，想起來有點可惜。而最近剛好從[全栈Redux实战](http://blog.kazaff.me/2015/10/08/[%E8%AF%91]%E5%85%A8%E6%A0%88Redux%E5%AE%9E%E6%88%98/)裏頭練習 Redux+React+Immutable app 的建構，發現過程蠻多部分是著重在測試上，索性藉由這個機會來實踐一下有關 unit test 的方法，未來的專案上能配上用場。
<!--more-->
學習過程建立兩個 github Repositories : 
- [redux-unit-testing](https://github.com/duncan60/redux-unit-testing)：著重在 redux 的測試
- [react-unit-testing](https://github.com/duncan60/react-unit-testing)：著重在 react 的測試

分開讓各自目的比較有區隔方便之後參考，所以這篇先來針對 redux testing 做一些分享。
開始前可以先從下面文章了解基楚應用：
[测试框架 Mocha 实例教程](http://www.ruanyifeng.com/blog/2015/12/a-mocha-tutorial-of-examples.html)
[React 测试入门教程](http://www.ruanyifeng.com/blog/2016/02/react-testing-tutorial.html)
[Babel 入门教程](http://www.ruanyifeng.com/blog/2016/01/babel.html)

## 環境建置

----------
開始測試前要先來認識一下測試環境：

package.json
```js
"devDependencies": {
    "babel-core": "^6.5.2",
    "babel-loader": "^6.2.2",
    "babel-polyfill": "^6.5.0",
    "babel-preset-es2015": "^6.5.0",
    "babel-preset-stage-0": "^6.5.0",
    "chai": "^3.5.0",
    "mocha": "^2.4.5",
    "mocha-loader": "^0.7.1",
    "webpack": "^1.12.13",
    "webpack-dev-server": "^1.14.1"
  },
  "dependencies": {
    "redux": "^3.2.1"
  }
```
測試案例使用 **es2015** 的語法，環境上必須使用 babel 相關的套件，babel6 開始將套件分開，所以透過 npm install 後記得 .babelrc 中也要設定。**mocha** 及 **chai** 是 test framework 及 assertion library 。
而要看測試結果，有兩種方式：terminal 或 browser， webpack 則用來協助我們能在 browser 上看測試結果。

terminal 測試結果

<img src="http://www.checkme.tw/wordpress/wp-content/uploads/2016/02/terminal＿result.png" alt="terminal＿result" width="503" height="552" class="alignnone size-full wp-image-1593" />

browser 測試結果

<img src="http://www.checkme.tw/wordpress/wp-content/uploads/2016/02/briwser_result.png" alt="briwser_result" width="495" height="658" class="alignnone size-full wp-image-1592" />

測試目標是 **redux**，所以別忘了安裝 redux。


## npm script

----------
package.json

```js
"scripts": {
    "test": "mocha --compilers js:babel-core/register --recursive",
    "test:watch": "npm run test -- --watch",
    "devtest": "webpack-dev-server --port 3001 --hot --colors --config webpack.test.config.js"
  }
```

從 terminal 運行測試前，需要使用 **--compilers** 來對 js 先進行 babel 的編譯，mocha 預設會測試 test 資料夾中的檔案 ，**--recursive**會對目錄下的子目錄案例進行測試。
如果不想放置在 test 中，可以指定：

```js
//指定資料夾
"test": "mocha --compilers js:babel-core/register 'xxx/' --recursive"
//--require 指定某個測試入口檔案
 "test": "mocha --compilers js:babel-core/register --require ./xxx/xx.js --recursive"
```

也可以 watch 檔案，更動程式後能立即看測試結果，如果要從 browser 上看測試結果，就可以去執行 webpack 相關的設定。

## unit testing flow

----------
測試案例參考了[全栈Redux实战]((http://blog.kazaff.me/2015/10/08/[%E8%AF%91]%E5%85%A8%E6%A0%88Redux%E5%AE%9E%E6%88%98/))教程的邏輯，再配上自己習慣的做法做修改，而它建立測試的步驟：

 - Step 1 : 應用邏輯測試
 - Step 2 : redux actions & redux reduces 測試
 - Step 3 : redux store 測試

使用 Redux 很重要的一點是習慣 pure function，讓 store 操作保持簡潔， 這樣也容易針對 function 去做 unit test，而第一步建立的 function 還未跟 redux 有關係，單純地檢驗回傳結果是否符合預期。
接著再結合 redux 的 Actions 跟 Reduces，去模擬操作 action type 的行為，經過 reducer 處理後， 檢驗回傳結果。最後模擬 store 發送 dispatch 及 getState 的狀況是否符合預期。

對照其中一個測試案例，會比較有感覺

Step 1 : 應用邏輯測試: 

src/core.js
```js
export function setEntries(stateEntries, entries) {
    return [
        ...stateEntries,
        ...entries
    ];
};
```
test/test_sepc.js
```
describe('setEntries', () => {
   it('adds the entries to the state', () => {
       const state = INITIAL_STATE;
       const entries = ['Trainspotting', '28 Days Later'];
       const nextState = setEntries(state.entries, entries);

       expect(nextState).to.deep.equal(['Trainspotting', '28 Days Later']);
   });
});
```

Step 2 : redux actions & reduces 測試

src/reducer.js
```js
export default function reducer(state = INITIAL_STATE, action) {
    switch (action.type) {
        case 'SET_ENTRIES':
            return {
                ...state,
                entries: setEntries(state.entries, action.entries)
            };
    }
    return state;
};
```
test/reducer_spec.js
```
describe('reducer', () => {
    it('handles SET_ENTRIES', () => {
        const state = INITIAL_STATE;
        const action = {type: 'SET_ENTRIES', entries: ['Trainspotting']}
        const nextState = reducer(state, action);

        expect(nextState).to.deep.equal({
            entries: ['Trainspotting'],
            vote   : {
                pair : [],
                tally: {}
            },
            winner: ''
        });
    });
});
```

Step 3 : redux store 測試

src/store.js
```js
export default function makeStore() {
	return createStore(reducer);
}
```
test/store_spec.js
```
describe('store', () => {
    it('is a Redux store configured with the correct reducer', () => {
        const store = makeStore();

        expect(store.getState()).to.deep.equal({
            ...INITIAL_STATE
        });

        store.dispatch({
            type   : 'SET_ENTRIES',
            entries: ['Trainspotting', '28 Days Later']
        });

        expect(store.getState()).to.deep.equal({
            ...INITIAL_STATE,
            entries: ['Trainspotting', '28 Days Later']
        });
    });
});
```

## 結論

----------
mocha 及 chai 還有不少細節及功能需要再去深入瞭解，但經過這樣的過程，思考起來，撰寫測試確實能幫助開發後期的測試，減少除錯時間， 不過的確需要花費不少時間，希望之後真的能堅持住先測試後開發ＸＤ。 