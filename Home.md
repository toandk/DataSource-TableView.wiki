#Create datasource class for TableView, support fetching list items from API and auto load more - part 1

TableView is one of most famous components using in Objective C. When using TableView, many developers often put it's delegate and datasource into ViewController. Therefore, we have to implement all of these functions on ViewController:

```
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return [self.dataArray count];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    static NSString *cellIdentifier = @"MyCell";
    // Reuse cell
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier];
    // Create new cell if not exist
    if(cell == nil) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault
        reuseIdentifier:cellIdentifier];
        }
    
    // Setup for current cell (For example: NSString)
    NSString *item = [self.dataArray objectAtIndex:indexPath.row];
    [cell.textLabel setText:item];
    
    return cell;
}
```
This implement makes our ViewController become bigger and bigger. We have to write this code again and again in every ViewController that has an UITableView. That why, for a better solution, we need seprate the datasource and delegate of TableView to the other class. This solution will make our code more clear and extendable. In the next sections, we will come to 2 parts: Create datasource class and allow it to fetch data from API and auto loading more

##1. Create TableView datasource class

First thing we need to implement is moving all code that implement delegate and datasource of TableView to new class, we can call it is BaseTVDataSourceController. So, what are properties we need in this class?
First thing is an array of data **NSArray *items** for seting up all cells in TableView. The second is Cell Identifier **NSString *cellIdentifier** for identify reuse cell.

```
@interface BaseTVDataSourceController()

@property (strong, nonatomic) NSArray *items;
@property (copy, nonatomic) NSString *cellIdentifier;

@end

@implementation BaseTVDataSourceController
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return [self.items count];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:self.cellIdentifier];

    if (cell == nil) {
        //...
    }
    
    // Get data for this cell
    id item = [self.items objectAtIndex:indexPath.row];
    
    // Setup cell
    //...
    
    return cell;
}
```

Take a look to setup cell code, depend on each type of cell, we need to implement a function to setup cell base on data given from **id item = [self.items objectAtIndex:indexPath.row];** There is a simple method to archieve it is create an class **TVTableViewCell** which has a function setup cell with an input data, and then, our function **- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath** will look like this:

```
-(UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    TVTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:self.cellIdentifier];

    if (cell == nil) {
        cell = [[TVTableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:self.cellIdentifier];
    }
    
    // Get data for this cell
    id item = [self.items objectAtIndex:indexPath.row];
    
    [cell setupCellWithData:item];
    
    return cell;
}
```

And here is our class **TVTableViewCell**:

```
@implementation TVTableViewCell

- (void)setupCellWithData:(id)data {
    self.textLabel.text = data;
}

@end
```
Util now, our code becomes a lot cleaner. But, considering another case, when our TableView has more than one type of cells, what should we do? Let's take a look to an example here, when we have a TableView which has 2 types of cells:

<img src='https://raw.githubusercontent.com/toandk/DataSource-TableView/master/images/sample.png' width='168'>

The first thing we need to do is creating data objects of 2 types of cells: **BannerDataObject** and **NormalItemData** and then, 2 TableViewCells corresponding to each row in sample:

- **BannerTableViewCell** which has a cover, a title label and a button:

<img src='https://raw.githubusercontent.com/toandk/DataSource-TableView/master/images/banner%20cell.png' width='500'>
	
```
- (void)setupCellWithData:(id)item {
    BannerDataObject *bannerData = item;
    nameLabel.text = [NSString stringWithFormat:@"banner %@", [bannerData objectForKey:@"name"]];
}
```

- **NormalTableViewCell** which has an icon and a title label: 

<img src='https://raw.githubusercontent.com/toandk/DataSource-TableView/master/images/normal%20cell.png' width='500'>
	
```
- (void)setupCellWithData:(id)item {
    NormalItemData *normalData = item;
    nameLabel.text = [NSString stringWithFormat:@"normal cell %@", [normalData objectForKey:@"name"]];
}
```

In this sample, I customize TableViewCell using xib files, so we need to register their nib:

```
- (void) registerNibWithTable:(UITableView*)tableView {
    [tableView registerNib:[NormalTableViewCell nib] forCellReuseIdentifier:[NormalTableViewCell nibName]];
    [tableView registerNib:[BannerTableViewCell nib] forCellReuseIdentifier:[BannerTableViewCell nibName]];
}
```
And now, our function **cellForRowAtIndexPath** will become like this:

```
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    id item = self.items[indexPath.row];
    static NSString *bannerIdentifier = @"BannerTableViewCell";
    static NSString *normalIdentifier = @"NormalTableViewCell";
    if ([item isKindOfClass:[BannerDataObject class]]) {
        BannerTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:bannerIdentifier];
        if (!cell) {
            cell = [[BannerTableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:bannerIdentifier];
        }
        else {
            [cell setupCellWithData:item];
        }
        return cell;
    }
    else {
        NormalTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:normalIdentifier];
        if (!cell) {
            cell = [[NormalTableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:bannerIdentifier];
        }
        else {
            [cell setupCellWithData:item];
        }
        return cell;
    }
}
```
Let take a look at this code, the first if statement is implementing BannerCell and the second one is for NormalCell. But these 2 statements look similar, except that the cell class name and it's identifier. Therefore, we can improve it by refactoring:

```
- (NSString*) getCellIdentifierWithItem:(id)item
                            atIndexPath:(NSIndexPath*)indexPath {
    if ([item isKindOfClass:[NormalItemData class]])
        return [NormalTableViewCell nibName];
    else return [BannerTableViewCell nibName];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    id item = self.items[indexPath.row];
    NSString *cellIdentify = [self getCellIdentifierWithItem:item atIndexPath:indexPath];
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentify];
    
    if (!cell) {
        cell = (UITableViewCell*)[[NSClassFromString(cellIdentify) alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:cellIdentify];
    }
    
    if ([cell respondsToSelector:@selector(setupCellWithData:)]) {
        [(BaseTableViewCell*) cell setupCellWithData:item];
    }
    return cell;
}
```

Break down this code, we can see that the function **cellForRowAtIndexPath**, **numberOfRowsInSection**, **heightForRowAtIndexPath** does not depending on the class of TableViewCell or the quantity of cell types. This concept make it solid and therefore, we can make it *inheritable* by seperate them into a base class called: *BaseTVDataSourceController*. And now, our **SampleTVDataSourceController** class only has 2 remains functions: 

```
- (void) registerNibWithTable:(UITableView*)tableView {
    [tableView registerNib:[NormalTableViewCell nib] forCellReuseIdentifier:[NormalTableViewCell nibName]];
    [tableView registerNib:[BannerTableViewCell nib] forCellReuseIdentifier:[BannerTableViewCell nibName]];
}

- (NSString*) getCellIdentifierWithItem:(id)item
                            atIndexPath:(NSIndexPath*)indexPath {
    if ([item isKindOfClass:[NormalItemData class]])
        return [NormalTableViewCell nibName];
    else return [BannerTableViewCell nibName];
}
```
Wow, that's a big improvement, right? Note that some of functions is not mentioned on this blog, such as: setup list data items or init datasource controller... For of  information please look at full sample code [here](https://github.com/toandk/DataSource-TableView)

##Where to go from here
Through this part, we understand how to make a datasource class for tableview and make it work even in case of many types of TableViewCell. In the [next part](http://github.com), you'll look at how to use it in case of fetching data items from network and implement loading more feature.

In the meantime, if you have any questions, please leave a comment bellow! And if you feel this article could be helpful, don't forget to star it on [Github](https://github.com/toandk/DataSource-TableView)
