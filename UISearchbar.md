目的，在原来类QQ侧滑工程上，加入通讯录功能以及通讯录搜索功能
### 下载初始Demo，作出部分修改
打开SecondViewController.swift文件，修改继承自UITableViewController<br>
在storyboard(以下简称sb)中删除原来的secondView，也就是蓝色背景的那个，拖动一个UITableViewController到该位置，连线navigation到secondView，segue属性是rootViewController，并绑定到SecondViewController.swift文件.修改cell的Identifier为`Cell`,修改cell的Style是Right Detail
### 设置SecondViewController.swift中tableview的datasource和delegate
```swift
import UIKit

class SecondViewController: UITableViewController {

    let items:NSMutableArray = [["name":"大本事","code":"10001"],["name":"二本事","code":"10010"],["name":"三本事","code":"10100"],["name":"四本事","code":"11000"],["name":"小本事","code":"11111"],["name":"没本事","code":"12301"],["name":"没文化","code":"12303"],["name":"迪迦","code":"20223"],["name":"奥特","code":"20339"],["name":"钢铁侠","code":"34303"],["name":"雷神","code":"30002"],["name":"绿巨人","code":"30434"],["name":"美国队长","code":"30043"],["name":"黑寡妇","code":"30234"]]
    override func viewDidLoad() {
        super.viewDidLoad()
    }
    override func numberOfSectionsInTableView(tableView: UITableView) -> Int {
        return 1
    }
    override func tableView(tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items.count
    }
    override func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCellWithIdentifier("Cell", forIndexPath: indexPath)
        
        cell.textLabel?.text = items[indexPath.row]["name"] as? String
        cell.detailTextLabel?.text = items[indexPath.row]["code"] as? String
        
        return cell
    }
}
```
这样，一个最简单的tableview就设置好了，下一步将进行设置搜索结果tableview
### 添加设置ResultsTableViewController,设置UISearchBar
在sb拖动一个新的tableview到SecondViewController右边，不用连线。这个表示图用于展示搜索结果<br>
新建一个ResultsTableViewController.swift文件。把刚才的tableview绑定到这个文件，同时对tableviewcell进行同样的设置，修改cell的Style是Right Detail
### 设置ResultsTableViewController
添加一个UISearchResultsUpdating协议，用户展现搜索结果
```swift
class ResultsTableViewController: UITableViewController,UISearchResultsUpdating
```
在`viewDidLoad()`方法上面申明两个可变数组
```swift
    var originalArray = NSMutableArray()
    var resultsArray = NSMutableArray()
```
第一个是初始数据，也就是搜索前的内容，第二个展现的是搜索后的内容<br>
此时xcode还是报错的，因为我们声明了UISearchResultsUpdating协议但是还没有实现，command＋单击进入这个协议发现里面只有一个方法，所以写下来要在didReceiveMemoryWaring()下面添加这个方法
```swift
func updateSearchResultsForSearchController(searchController: UISearchController) {
        <#code#>
    }
```
### 添加UISearchBar,并关联两个tableview
回到`SecondViewController.swift`，在viewDidload()上加上这句`var searchController: UISearchController!`,再添加一个方法
```swift
func initSearchController(){
        //1
        
        let searchResultsController = ResultsTableViewController()
        searchResultsController.originalArray = items
        searchController = UISearchController(searchResultsController: searchResultsController)
        searchController.searchResultsUpdater = searchResultsController
        
        //2
        searchController.hidesNavigationBarDuringPresentation = true
        searchController.dimsBackgroundDuringPresentation = true
        //3
        let searchBar = searchController.searchBar
        self.tableView.tableHeaderView = searchBar
        searchBar.sizeToFit()
        //4
        //把取消按钮的文本从cancel改成取消
        searchBar.setShowsCancelButton(true, animated: true)
        let button = searchBar.valueForKey("cancelButton")
        button?.setTitle("取消", forState: .Normal)
        searchBar.setShowsCancelButton(false, animated: true)
    }
```
1. 找到刚才的结果控制器并关联，把items数组数据传递过去
2. 把searchBar添加到表头显示
在viewDidload()中运行方法
```
    override func viewDidLoad() {
        super.viewDidLoad()
        initSearchController()
    }
```
### 修改ResultsTableViewController
修改updateSearchResultsForSearchController方法如下
```swift
    func updateSearchResultsForSearchController(searchController: UISearchController) {
        let searchBar = searchController.searchBar
        let target = searchBar.text
        var filteredArray = NSMutableArray()
        //名字包含输入内容或者工号以输入内容开头
        let predicate = NSPredicate(format: "name CONTAINS %@ || code BEGINSWITH %@",target!,target!)
        let results = originalArray.filteredArrayUsingPredicate(predicate)
        
        for item in results{
            filteredArray.addObject(item)
        }
        resultsArray = filteredArray
        filteredArray = []
        self.tableView.reloadData()
    }
```
设置tableView的dataSource和Delegate，此处不放代码