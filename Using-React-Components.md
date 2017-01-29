It is possible to use any React Native component ClojureScript via Reagent, including both built-in React Native components and those pulled in as npm dependencies. However, some components may require additional work to get working. This page collects short recipes for using React Native component in Reagent - please add your own.

Note that typically these snippets work similarly for both re-natal and boot-react-native.

## react-native-video

```clojure

;; in package.json: "react-native-video": "^0.9.0"

(def video (r/adapt-react-class (.-default (js/require "react-native-video/Video.js"))))

(defn my-ui []
   [video {:source {:uri uri}
          :muted true
          :repeat true
          :style {:width 400 :height 300)
          :resizeMode "cover"}])
```