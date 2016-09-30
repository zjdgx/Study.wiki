###2016/09/30: 
  less: 双倍屏
    @doubleRatio: ~"only screen and (-webkit-min-device-pixel-ratio: 2),
      only screen and (min--moz-device-pixel-ratio: 2),
      only screen and (-o-min-device-pixel-ratio: 2/1),
      only screen and (min-device-pixel-ratio: 2),
      only screen and (min-resolution: 2dppx),
      only screen and (min-resolution: 192dpi)";
    调用方法：
      @media @doubleRatio {
        .element {
          {css styles}
        }
      }

###2016/0929:
  safari不支持localStorage, 会导致页面错误, 后面的代码不执行.