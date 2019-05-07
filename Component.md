在 React 的中最基本的單元為元件(Component)，每個元件也可以包含一個以上的子元件，並依照需求組裝成一個組合式的元件。

以下`...`為省略程式碼
    
    // Demo.js 父元件
    class Demo extends Component {
      ...

      render() {
        return(
          <div>
            <Form
              getName={this.getName}
              getGender={this.getGender}
              name={this.state.name}
              gender={this.state.gender}
            />
            ...
          </div>
        )
      }
    }

Demo component傳了4個props給Form component，所以在Form component中就可以使用這4個props。

    // Form.js 子元件
    class Form extends Component {
      render() {
        return(
          <div>
            Name:
            <input
              type="text"
              value={this.props.name}
              onChange={this.props.getName} /><br/>
            <label>
              <input
                type="radio"
                value="male"
                checked={this.props.gender === "male"}
                onChange={this.props.getGender} />
                Male
            </label>
            <label>
              <input
                type="radio"
                value="female"
                checked={this.props.gender === "female"}
                onChange={this.props.getGender} />
                Female
            </label>
          </div>
        )
      }
    }

以下是一般 React Component 撰寫的主要兩種方式：

1.使用 ES6 的 Class

    class HelloComponent extends React.Component {
	// render 是 Class based 元件唯一必須的方法（method）
        render() {
		return (
			<div>Hello World!</div>
		);
        }
    }

    // 將 <HelloComponent /> 元件插入 id 為 root的 DOM 元素中
    ReactDOM.render(<MyComponent/>, document.getElementById('root'));    

2.使用 Functional Component 寫法(沒有內部state):

    const HelloComponent = () => (
     <div>Hello World!</div>
    );

    // 將 <HelloComponent /> 元件插入 id 為 root的 DOM 元素中
    ReactDOM.render(<HelloComponent />, document.getElementById('root'));