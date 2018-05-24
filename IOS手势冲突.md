当给一个view或子view添加不止一个手势的时候，view会首先触发符合属于自己的手势，而终止后面的手势
但是当给一个view添加多个手势的时候，就势必会造成手势冲突，手势识别器requireGestureRecognizerToFail:这个方法就很好地解决这个问题.
下面是范例，给view添加单机和双击点击事件
eg:
UITapGestureRecognizer *tap = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(singleClick)];
    tap.numberOfTapsRequired = 1;
    [self.view addGestureRecognizer:tap];
    
    UITapGestureRecognizer *doubleTap = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(doubleClick)];
    doubleTap.numberOfTapsRequired = 2;
    ## **[tap requireGestureRecognizerToFail:doubleTap];**
    [self.view addGestureRecognizer:doubleTap];
